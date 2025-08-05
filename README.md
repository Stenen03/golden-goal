# sponsormatch_mvp.py
# Enkel MVP för SponsorMatch AI utan databas eller ML

import streamlit as st
import pandas as pd
from geopy.distance import geodesic

# --- Ladda data ---
@st.cache_data
def load_data():
    assoc_df = pd.read_csv("data/associations_prepared.csv")
    comp_df = pd.read_csv("data/companies_prepared.csv")
    return assoc_df, comp_df

# --- Matchningslogik ---
def match_sponsors(assoc, companies, max_distance_km=25):
    assoc_coords = (assoc['latitude'], assoc['longitude'])
    assoc_size = assoc['size_bucket']

    results = []
    for _, comp in companies.iterrows():
        comp_coords = (comp['latitude'], comp['longitude'])
        distance = geodesic(assoc_coords, comp_coords).km
        if distance <= max_distance_km:
            # Enkel storleksmatchning
            size_score = 1.0 if comp['size_bucket'] == assoc_size else 0.5
            # Kombinerat score
            score = (1 - (distance / max_distance_km)) * 0.6 + size_score * 0.4
            results.append({
                'company': comp['name'],
                'distance_km': round(distance, 1),
                'size_bucket': comp['size_bucket'],
                'score': round(score, 3),
                'district': comp.get('district', 'Unknown')
            })
    results.sort(key=lambda x: x['score'], reverse=True)
    return results

# --- Streamlit UI ---
st.set_page_config(page_title="SponsorMatch MVP", layout="centered")
st.title("🌟 SponsorMatch MVP")

st.markdown("Välj en förening för att hitta matchande sponsorer baserat på avstånd och storlek.")

associations, companies = load_data()

# Säkerställ att nödvändiga kolumner finns
required_columns = ['name', 'latitude', 'longitude', 'size_bucket']
missing_cols = [col for col in required_columns if col not in associations.columns]

if missing_cols:
    st.error(f"❌ Följande kolumner saknas i associations_prepared.csv: {', '.join(missing_cols)}")
    st.stop()

assoc_names = associations['name'].dropna().tolist()
selected_assoc = st.selectbox("Välj förening", assoc_names)

assoc_row = associations[associations['name'] == selected_assoc].iloc[0]

# Visa info om vald förening
try:
    st.write(f"**Storlek:** {assoc_row['size_bucket'].capitalize()}")
    st.write(f"**Koordinater:** ({assoc_row['latitude']}, {assoc_row['longitude']})")
except KeyError as e:
    st.warning(f"Kolumn saknas: {e}. Kontrollera din CSV-fil.")

if st.button("Hitta sponsorer"):
    matches = match_sponsors(assoc_row, companies)
    if matches:
        st.success(f"Hittade {len(matches)} sponsorer inom 25 km")
        top_matches = pd.DataFrame(matches[:10])
        st.dataframe(top_matches)
    else:
        st.warning("Inga matchande sponsorer hittades.")