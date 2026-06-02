# etl_stock.py
este es un script ETL que lee SCV de ventas, que carga a SQlite y genera un reporte en formato Excel con los totales de cada producto.
 
import sqlite3
import pandas as pd
from datetime import datetime

DB = 'stock.db'
CSV = 'ventas.csv'

def crear_db():
    conn = sqlite3.connect(DB)
    conn.execute('''CREATE TABLE IF NOT EXISTS stock
                    (id INTEGER PRIMARY KEY, producto TEXT, cantidad INTEGER, precio REAL)''')
    conn.commit()
    conn.close()

def cargar_csv():
    df = pd.read_csv(CSV)
    conn = sqlite3.connect(DB)
    df.to_sql('ventas', conn, if_exists='replace', index=False)
    conn.close()
    print(f"{len(df)} registros cargados desde {CSV}")

def reporte_excel():
    conn = sqlite3.connect(DB)
    query = '''SELECT producto, SUM(cantidad) as total_vendido,
               AVG(precio) as precio_promedio
               FROM ventas GROUP BY producto'''
    df = pd.read_sql(query, conn)
    archivo = f"reporte_{datetime.now().strftime('%Y%m%d')}.xlsx"
    df.to_excel(archivo, index=False)
    conn.close()
    print(f"Reporte generado: {archivo}")
    print(df.head())

if __name__ == '__main__':
    crear_db()
    cargar_csv()
    reporte_excel()


#instrucciones de uso


1. pip install pandas openxy

2. creo ventas.csv con:
   producto,cantidad,precio\nLech
   e,10,150\nPan,5,80

3. python_etl.py

4. Te genera un reporte_20260602.xlsx
   con totales
