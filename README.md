# 🏡 House Prediction 
![House_Prediction ](https://github.com/Imyairgonzalez/house_predicction_with_API/blob/3ed8c45fccf7b8603757cf94639ef780f052e4dc/3.png)
In this repository build a linear regresion to predict the price of the house based on the numbrs of bedrooms and the sqft.

## 🛠️ Tecnologías
* **Framework:** FastAPI, Uvicorn
* **Machine Learning:**  Scikit-Learn, Pandas, Numpy.

## 📁 Estructura
```text
.
├── README.md
├── __pycache__
│   └── main.cpython-314.pyc
├── house_price_model.pkl
├── linear_regression_houses.ipynb
├── main.py
├── requirements.txt
└── test.ipynb
```

## ⚙️ Instalación y Uso

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/Imyairgonzalez/house_predicction_with_API
   cd house_predicction_with_API
   ```

2. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Iniciar el servidor:**
   ```bash
   uvicorn main:app --reload
   ```

Documentación interactiva disponible en: `http://127.0.0.1/predict`

## 🔌 Individual Predict or Batch.


![Individual Prediction ](https://github.com/Imyairgonzalez/house_predicction_with_API/blob/3ed8c45fccf7b8603757cf94639ef780f052e4dc/1.png)



**Entrada (`Request Body`):**
```json
{
  "size_sqft": "float",
  "bedrooms": "float"
}
```

![Batch Prediction ](https://github.com/Imyairgonzalez/house_predicction_with_API/blob/3ed8c45fccf7b8603757cf94639ef780f052e4dc/2.png)

**Salida (`Response`):**
```json
{
  "price": "float"
}
```


