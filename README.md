# SQL-gyakorlati-alkalmazasa
2. Projektmappa létrehozása

```bash
mkdir streamlit-projekt
cd streamlit-projekt
```

4. Virtuális környezet létrehozása
```bash
python3 -m venv venv
```


Ezzel létrejön egy venv nevű könyvtár, amely elkülönített Python-környezetet biztosít.
4. Virtuális környezet aktiválása
```bash
source venv/bin/activate
```

Ha sikeres, a terminál elején megjelenik a (venv) jelzés.
5. Pip frissítése
```bash
python -m pip install --upgrade pip
```

6. Streamlit telepítése

```bash
pip install streamlit
```

8. Telepítés ellenőrzése

```bash
streamlit --version
```

10. Streamlit alkalmazás indítása
Hozz létre egy app.py fájlt:

```python
import streamlit as stst.title("Első Streamlit alkalmazásom")
st.write("Sikeresen elindítottam a Streamlitet Linuxon!")
```


Indítás:
```bash
streamlit run app.py
```

A böngészőben általában ezen a címen lesz elérhető:
http://localhost:8501


Fontos tudnivalók
- A venv minden projekthez külön virtuális környezetet biztosít.
- A pip install parancsot mindig aktivált virtuális környezetben használd.
- A Streamlit használatához nem szükséges minden alkalommal sudo.
- Ha bezárod a terminált, a következő használat előtt újra aktiválnod kell a környezetet.
Későbbi indítás:
```bash
cd streamlit-projekt
source venv/bin/activate
streamlit run app.py
```


Virtuális környezet kikapcsolása:
```bash
deactivate
```
