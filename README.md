<div align="center">

<img src="Logo.jpg" alt="Logo de Ganchillo Estelar" width="150">

# Calculadora de Amigurumi

**Ponle precio justo a cada amigurumi** 🧶

Página web que calcula el precio de venta de tus tejidos a partir de los materiales, las horas de trabajo y tu ganancia.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

[**Abrir la calculadora**](https://erick310798.github.io/amigurumi-calculadora/) · [**Descargar la app para Android**](https://github.com/Erick310798/amigurumi-calculadora-android/releases/latest)

</div>

## Capturas

<div align="center">

<img src="docs/capturas/calculadora.png" alt="Calculadora con el precio sugerido y el desglose de costos" width="800">

| Inicio | Modo oscuro |
|:---:|:---:|
| <img src="docs/capturas/inicio.png" alt="Pantalla de inicio" width="400"> | <img src="docs/capturas/calculadora-oscuro.png" alt="Calculadora en modo oscuro" width="400"> |

### En el celular

| Inicio | Calculadora | Resultado |
|:---:|:---:|:---:|
| <img src="docs/capturas/celular-inicio.png" alt="Inicio en el celular" width="220"> | <img src="docs/capturas/celular-calculadora.png" alt="Calculadora en el celular" width="220"> | <img src="docs/capturas/celular-resultado.png" alt="Precio sugerido en el celular" width="220"> |

</div>

## Funciones

- 🧵 **Materiales:** agrega hilo, ojitos, relleno, empaque u otros insumos con su costo y cantidad.
- ⏰ **Mano de obra:** suma tus horas de tejido según tu tarifa.
- 📊 **Desglose:** mira cuánto pesa cada costo en el precio final.
- 💰 **Ganancia a tu medida:** ajusta los gastos indirectos y el margen; la página los recuerda.
- 🌎 **Varias monedas:** dólar, peso mexicano, euro, sol, quetzal, lempira y boliviano.
- 📄 **Cotización:** imprímela o guárdala en PDF desde el navegador.
- 📱 **Para celular y computadora:** se adapta al tamaño de la pantalla y al modo oscuro.

## Cómo se calcula el precio

```text
Costo directo      = materiales + (horas × tarifa)
Gastos indirectos  = costo directo × % CIF
Ganancia           = (costo directo + gastos indirectos) × % margen
Precio sugerido    = costo directo + gastos indirectos + ganancia
```

**Ejemplo de las capturas:** $9.50 de materiales y 6 horas a $4, con 10 % de gastos indirectos y 30 % de margen, dan un precio sugerido de **$47.91**.

## App para Android

¿Prefieres tenerla en tu celular y usarla sin internet? Descarga la APK desde la [última versión publicada](https://github.com/Erick310798/amigurumi-calculadora-android/releases/latest).

El código de la app está en [amigurumi-calculadora-android](https://github.com/Erick310798/amigurumi-calculadora-android).

## Usar el proyecto en tu computadora

No hay nada que instalar: clona el repositorio y abre `index.html` en tu navegador.

```bash
git clone https://github.com/Erick310798/amigurumi-calculadora.git
```

| Archivo | Contenido |
|---|---|
| `index.html` | Pantallas de inicio, moneda y calculadora |
| `style.css` | Diseño, modo oscuro y formato de impresión |
| `script.js` | Cálculo del precio y manejo de los datos |

<div align="center">

---

Hecho a mano, con cariño 💗

</div>
