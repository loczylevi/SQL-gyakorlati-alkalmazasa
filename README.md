# SQL-gyakorlati-alkalmazasa
2. Projektmappa létrehozása
mkdir streamlit-projekt
cd streamlit-projekt


3. Virtuális környezet létrehozása
python3 -m venv venv


Ezzel létrejön egy venv nevű könyvtár, amely elkülönített Python-környezetet biztosít.
4. Virtuális környezet aktiválása
source venv/bin/activate


Ha sikeres, a terminál elején megjelenik a (venv) jelzés.
5. Pip frissítése
python -m pip install --upgrade pip


6. Streamlit telepítése
pip install streamlit


7. Telepítés ellenőrzése
streamlit --version


8. Streamlit alkalmazás indítása
Hozz létre egy app.py fájlt:
import streamlit as stst.title("Első Streamlit alkalmazásom")st.write("Sikeresen elindítottam a Streamlitet Linuxon!")



Indítás:
streamlit run app.py


A böngészőben általában ezen a címen lesz elérhető:
http://localhost:8501


Fontos tudnivalók
- A venv minden projekthez külön virtuális környezetet biztosít.
- A pip install parancsot mindig aktivált virtuális környezetben használd.
- A Streamlit használatához nem szükséges minden alkalommal sudo.
- Ha bezárod a terminált, a következő használat előtt újra aktiválnod kell a környezetet.
Későbbi indítás:
cd streamlit-projekt
source venv/bin/activate
streamlit run app.py


Virtuális környezet kikapcsolása:
deactivate
