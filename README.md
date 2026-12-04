# Innovaciber · Base de datos de e-commerce en BigQuery

Proyecto en equipo del bootcamp de Data Science e IA de **The Bridge** (2026).

Diseñamos la base de datos relacional de **Innovaciber**, una tienda online ficticia de tecnología. La creamos en **Google BigQuery** desde Python, la llenamos con datos sintéticos y la comprobamos con consultas SQL de negocio.

## Qué contiene

| Carpeta / archivo | Contenido |
|---|---|
| `notebooks/01_setup_bigquery.ipynb` | Conexión a Google Cloud con una cuenta de servicio, creación del dataset y de las 8 tablas con su esquema |
| `notebooks/data_generation.ipynb` | Generación de datos sintéticos con Faker y carga en BigQuery |
| `notebooks/03_queries_verification.ipynb` | Cinco consultas SQL de negocio para comprobar que el modelo funciona |
| `docs/er_diagrama.png` | Diagrama entidad-relación |
| `docs/normalizacion.md` | Reglas de negocio, normalización hasta 3FN y decisiones de diseño |
| `docs/SQL Murder.md` | Ejercicio aparte de práctica de SQL (SQL Murder Mystery) |

## Modelo de datos

![Diagrama entidad-relación](docs/er_diagrama.png)

Ocho tablas, creadas en este orden para respetar las dependencias:

1. `categories`
2. `customers`
3. `products` → `categories`
4. `orders` → `customers`
5. `order_items` → `orders`, `products`
6. `payments` → `orders`
7. `shipments` → `orders`
8. `reviews` → `customers`, `products`

Algunas decisiones de diseño (más detalle en `docs/normalizacion.md`):

- `order_items` resuelve la relación muchos a muchos entre pedidos y productos.
- El precio unitario se guarda en `order_items` para conservar el precio del momento de la compra, aunque el producto cambie de precio después.
- Pagos y envíos van en tablas propias, separadas de `orders`.

## Datos sintéticos

El notebook `data_generation.ipynb` genera:

- 10 categorías y 70 productos de electrónica, con precio de venta y coste;
- 500 clientes con país, ciudad y canal de captación;
- 2.000 pedidos de los últimos 12 meses, con 2 o 3 productos cada uno;
- un pago y un envío por pedido;
- reseñas para alrededor del 35 % de las líneas de pedido.

## Consultas de negocio

En `03_queries_verification.ipynb`:

1. Ingresos y número de pedidos por mes
2. Top 10 productos más vendidos
3. Pedidos y ticket medio por país
4. Tiempo medio de entrega por país
5. Margen bruto por categoría

## Limitaciones

Los datos son aleatorios, así que los resultados sirven para comprobar que el modelo y las consultas funcionan, no para sacar conclusiones:

- Todos los pedidos están entregados y todos los pagos completados.
- El país de envío no tiene relación con el país del cliente.
- Las reseñas se asignan a clientes al azar, no a quien compró el producto.
- Hay países con muy pocos clientes, por eso el ticket medio por país varía tanto.

## Cómo ejecutarlo

1. Crea un entorno virtual e instala las dependencias:

   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   pip install -r requirements.txt
   ```

2. Crea en Google Cloud una cuenta de servicio con permisos de BigQuery y descarga su clave JSON. **No la subas al repositorio.**

3. Crea un archivo `.env` en la raíz con estas variables:

   ```
   GCP_PROJECT_ID=tu-proyecto
   BQ_DATASET_ID=datalearn_academy
   GOOGLE_APPLICATION_CREDENTIALS=credentials/service_account.json
   ```

4. Ejecuta los notebooks en orden: `01_setup_bigquery` → `data_generation` → `03_queries_verification`.

## Tecnologías

Python · Google BigQuery · SQL · Google Cloud (cuenta de servicio) · pandas · Faker · python-dotenv

## Equipo

Proyecto de cuatro personas (ver colaboradores del repositorio).
María Teresa López Delgado se encargó de la conexión con Google Cloud y del notebook `01_setup_bigquery`.
