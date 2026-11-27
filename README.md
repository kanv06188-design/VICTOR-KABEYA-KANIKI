# KAN.C

import pandas as pd

AUTEUR, TARIF, SEUIL = "Kanyiki Kabeya Victor", 150, 50000      # CDF/kWh ; CDF/mois
MOIS = ["Janvier","Février","Mars","Avril","Mai","Juin","Juillet","Août",
        "Septembre","Octobre","Novembre","Décembre"]
BASE = {"Client 001 – Kinshasa": 185, "Client 002 – Gombe": 260, "Client 003 – Limete": 340}

lignes = [(c, m+1, MOIS[m], b + (((12+m)*37 + i*53) % 60))
          for i, (c, b) in enumerate(BASE.items()) for m in range(12)]
df = pd.DataFrame(lignes, columns=["Client", "N° mois", "Mois", "Consommation (kWh)"])
df["Montant (CDF)"] = df["Consommation (kWh)"] * TARIF
df["Alerte"] = df["Montant (CDF)"].gt(SEUIL).map({True: "Seuil dépassé", False: ""})

synthese = df.groupby(["N° mois", "Mois"], as_index=False)["Montant (CDF)"].sum()
print(AUTEUR, "| clients :", df["Client"].nunique(), "| total 2026 :", f"{synthese['Montant (CDF)'].sum():,.0f} CDF")

with pd.ExcelWriter("Kanyiki_Kabeya_Victor_SNEL_pandas_2026.xlsx") as w:
    df.to_excel(w, sheet_name="Facturation", index=False)
    synthese.to_excel(w, sheet_name="Synthèse mensuelle", index=False)
