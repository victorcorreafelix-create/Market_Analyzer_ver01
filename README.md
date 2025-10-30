# 🎈 Blank app template

# app.py - Production Market Opportunity Analyzer
import streamlit as st
import pandas as pd
import numpy as np
import plotly.express as px
import plotly.graph_objects as go
from google.cloud import firestore
import os
from census import Census
from us import states
import requests  # For ZIP-to-town lookup if needed

# Config
st.set_page_config(page_title="Market Opportunity Analyzer PRO", layout="wide")
CENSUS_KEY = st.secrets["d22a63a947bfa0555ffcc14268f27a40000173b2"]
if not CENSUS_KEY:
    st.error("Set CENSUS_API_KEY env var!")
    st.stop()

Firestore — Secure via Streamlit Secrets
from google.cloud import firestore
db = firestore.Client.from_service_account_json_info(st.secrets["AQ.Ab8RN6KGCL3NY49kRyARq7zZIKYiy03kGWTZ0DKDVtpY6EmKHg"])


# ACS Variables (2023 5-Year)
ACS_VARS = {
    'population': 'B01003_001E',  # Total population
    'median_income': 'B19013_001E',  # Median household income
    'median_age': 'B01002_001E',  # Median age
    'bachelor_degree_pct': 'B15003_022E'  # Bachelor's degree or higher (25+ yrs, estimate; use pct in calc)
}

@st.cache_data(ttl=3600)  # Cache fetches 1hr
def fetch_demographics(input_val, input_type='zip'):
    """Fetch demographics from Census API by ZIP or town."""
    c = Census(CENSUS_KEY)
    if input_type == 'zip':
        geo = {'for': f'zip code tabulation area:{input_val}'}
    else:  # town: assume format 'Town, State'
        town, state_abbr = input_val.split(', ')
        state_fips = states.lookup(state_abbr).fips
        geo = {'for': 'place:*', 'in': f'state:{state_fips}'}
        # Filter to town name post-fetch (API doesn't support name directly)

    data = c.acs5.get(list(ACS_VARS.values()) + ['NAME'], geo)
    df = pd.DataFrame(data)
    if df.empty:
        return None

    # Post-process
    df['NAME'] = df['NAME'].str.extract(r'^(.*?),')
    df['zip_or_town'] = input_val
    df = df.rename(columns={v: k for k, v in ACS_VARS.items()})
    df['bachelor_degree_pct'] = (df['bachelor_degree_pct'].astype(float) / df['population'].astype(float)) * 100
    df = df[['zip_or_town', 'NAME', 'population', 'median_income', 'median_age', 'bachelor_degree_pct']].astype({
        'population': 'int', 'median_income': 'int', 'median_age': 'float', 'bachelor_degree_pct': 'float'
    })
    return df.iloc[0] if not df.empty else None

def store_demographics(doc_id, data):
    """Store in Firestore: doc_id = ZIP or 'town_state'."""
    db.collection('demographics').document(doc_id).set(data)

@st.cache_data(ttl=3600)
def get_all_demographics(state_fips=None):
    """Query Firestore for all (or state-filtered) demographics."""
    docs = db.collection('demographics').stream()
    df = pd.DataFrame([doc.to_dict() for doc in docs])
    if state_fips:
        df = df[df['state_fips'] == state_fips]  # If stored
    return df

def find_comparables(target_data, tolerance=0.2, max_results=10):
    """Find up to 10 similar towns using Euclidean distance on normalized vars."""
    all_df = get_all_demographics()
    if all_df.empty:
        st.warning("Database empty. Fetch more data first.")
        return pd.DataFrame()

    # Normalize vars
    for col in ['population', 'median_income', 'median_age', 'bachelor_degree_pct']:
        min_val, max_val = all_df[col].min(), all_df[col].max()
        all_df[f'{col}_norm'] = (all_df[col] - min_val) / (max_val - min_val + 1e-6)
        target_data[f'{col}_norm'] = (target_data[col] - min_val) / (max_val - min_val + 1e-6)

    # Distance score
    vars_norm = [f'{col}_norm' for col in ['population', 'median_income', 'median_age', 'bachelor_degree_pct']]
    all_df['distance'] = np.sqrt(np.sum((all_df[vars_norm] - target_data[vars_norm].values)**2, axis=1))
    all_df = all_df[all_df['zip_or_town'] != target_data['zip_or_town']]  # Exclude self

    # Filter by tolerance (e.g., all distances < tolerance * sqrt(4) ~0.89)
    threshold = tolerance * np.sqrt(len(vars_norm))
    comparables = all_df[all_df['distance'] < threshold].nsmallest(max_results, 'distance')
    return comparables.drop(columns=['distance'] + [f'{col}_norm' for col in vars_norm])

# Bulk Populate Sample (Run once: e.g., for MA ZIPs)
def populate_db_sample(state_abbr='MA', num_zips=100):
    """Example: Fetch and store sample ZIPs for a state."""
    state_obj = states.lookup(state_abbr)
    c = Census(CENSUS_KEY)
    zips = [f"{state_obj.fips:02d}001"]  # Placeholder; in prod, get real ZIP list from API or file
    # Real impl: Use Census API for all ZIPs in state (paginated)
    for zip_code in zips[:num_zips]:  # Limit
        data = fetch_demographics(zip_code, 'zip')
        if data is not None:
            store_demographics(zip_code, data.to_dict())
    st.success(f"Populated {num_zips} sample records for {state_abbr}.")

# UI
st.title("Market Opportunity Analyzer **PRO** (Real Census Data)")
st.markdown("Enter ZIP or town → Fetch demographics → Analyze business opportunities.")

# Sidebar: Settings + Populate
with st.sidebar:
    st.header("Settings")
    tolerance = st.slider("Similarity Tolerance (±%)", 0.0, 0.5, 0.2) / 100
    if st.button("Populate Sample DB (MA ZIPs)"):
        populate_db_sample('MA', 50)  # Adjust as needed

    uploaded_file = st.file_uploader("Upload Business Data (CSV)", type='csv')

# Input
input_type = st.radio("Input Type", ["ZIP Code", "Town Name (e.g., 'Boston, MA')"])
user_input = st.text_input("Enter ZIP or Town", placeholder="e.g., 02101 or Boston, MA")

if user_input:
    with st.spinner("Fetching demographics..."):
        target_data = fetch_demographics(user_input, 'zip' if input_type == 'ZIP Code' else 'town')
        if target_data is not None:
            store_demographics(target_data['zip_or_town'], target_data.to_dict())
            st.success(f"Fetched for {target_data['NAME']}")
        else:
            st.error("No data found. Try another input.")
            st.stop()

    # Display Target
    col1, col2, col3, col4 = st.columns(4)
    col1.metric("Population", f"{target_data['population']:,}")
    col2.metric("Median Income", f"${target_data['median_income']:,.0f}")
    col3.metric("Median Age", f"{target_data['median_age']:.1f}")
    col4.metric("Bachelor's %", f"{target_data['bachelor_degree_pct']:.1f}%")

    # Business Category (from upload or mock)
    if uploaded_file:
        df_business = pd.read_csv(uploaded_file)
        business_cols = [c for c in df_business.columns if c not in ['zip_or_town', 'Town', 'Population']]
    else:
        # Mock fallback
        df_business = pd.DataFrame({'Restaurant': [20], 'Gym': [3]}, index=[target_data['zip_or_town']])
        business_cols = df_business.columns.tolist()
    business_category = st.selectbox("Business Category", business_cols)

    # Find Comparables (≤10)
    comparables_df = find_comparables(target_data, tolerance)
    if comparables_df.empty:
        st.error("No comparables found. Widen tolerance or populate more data.")
        st.stop()

    # Limit to 10 for dropdown
    top_comparables = comparables_df.head(10)
    comparable_town = st.selectbox("Select a Comparable Town", top_comparables['NAME'].tolist())

    # Analysis (Density, etc. - adapt from mock)
    # Assume df_business has rows for all towns/ZIPs; merge with comparables
    analysis_df = pd.concat([target_data.to_frame().T.assign(NAME=target_data['NAME'], Type='Target'),
                             comparables_df.assign(Type='Comparable')])
    analysis_df['Density'] = df_business.get(business_category, 0) / analysis_df['population'] * 1000  # Placeholder; merge real
    comp_avg = analysis_df[analysis_df['Type'] == 'Comparable']['Density'].mean()
    diff = (analysis_df[analysis_df['Type'] == 'Target']['Density'].iloc[0] - comp_avg) / comp_avg
    saturation = "**Under-served**" if diff < -0.15 else "**Saturated**" if diff > 0.15 else "**Average**"

    st.subheader(f"Analysis: {comparable_town} vs {target_data['NAME']}")
    st.markdown(f"**Opportunity:** {saturation}")

    # Table
    display_df = analysis_df[['NAME', 'population', 'median_income', 'median_age', 'bachelor_degree_pct', 'Type']]
    st.dataframe(display_df.style.highlight_subset(analysis_df['Type'] == 'Target', 'yellow'))

    # Charts (from mock: bar, radar, map - add Lat/Lon if in data)
    tab1, tab2 = st.tabs(["Density Bar", "Radar"])
    with tab1:
        fig = px.bar(analysis_df, x='NAME', y='Density', color='Type')
        st.plotly_chart(fig)
    with tab2:
        radar_df = analysis_df[['population', 'median_income', 'median_age', 'bachelor_degree_pct']].T
        fig = go.Figure(data=go.Scatterpolar(r=radar_df[0], theta=radar_df.index))
        st.plotly_chart(fig)

    # Download
    csv = analysis_df.to_csv(index=False).encode()
    st.download_button("Download Analysis", csv, f"{user_input}_{business_category}.csv")
