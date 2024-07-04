Welcome to the orangehrm wiki!

Claro, aquí tienes un ejemplo de una wiki básica que podrías agregar a tu repositorio de GitHub para documentar tu proyecto de automatización con Selenium y Python usando la metodología Page Object:

---

## Automatización de Login con Selenium y Python

Este proyecto tiene como objetivo automatizar el proceso de inicio de sesión en una aplicación web utilizando Selenium y Python, siguiendo la metodología Page Object. En este caso, se automatiza el login en la siguiente URL: [https://opensource-demo.orangehrmlive.com/web/index.php/auth/login](https://opensource-demo.orangehrmlive.com/web/index.php/auth/login).

### Estructura del Proyecto

El proyecto está estructurado en tres archivos principales:

1. **orangFunctions.py**: Contiene la clase `funcionesGlobales` que define métodos para navegación, captura de elementos y acciones globales.
   
   ```python
   class funcionesGlobales:
       def __init__(self, driver):
           self.driver = driver
           
       def navegar(self, url):
           # Método para navegar a una URL específica
           ...
           
       def captureUser(self, selector):
           # Método para capturar el nombre de usuario
           ...
           
       def capturePassword(self, selector):
           # Método para capturar la contraseña
           ...
           
       def globalInput(self, selector):
           # Método para obtener un elemento y realizar acciones globales
           ...
   ```

2. **orangePage.py**: Define la clase `paginaLogin` que encapsula la lógica de la página de inicio de sesión.

   ```python
   from orangFunctions import funcionesGlobales
   
   class paginaLogin:
       def __init__(self, driver):
           self.driver = driver
           
       def login(self):
           # Método para iniciar sesión
           ...
   ```

3. **orangeTest.py**: Contiene casos de prueba utilizando unittest para probar la funcionalidad de inicio de sesión.

   ```python
   import unittest
   from selenium import webdriver
   from orangFunctions import funcionesGlobales
   from orangePage import paginaLogin
   
   class TestOrangeLogin(unittest.TestCase):
       def setUp(self):
           self.driver = webdriver.Chrome()
           
       def test1(self):
           # Caso de prueba para iniciar sesión
           ...
           
   if __name__ == "__main__":
       unittest.main()
   ```

### Uso de Metodología Page Object

Se implementa la metodología Page Object para mantener la separación entre la lógica de prueba y la estructura de la página web. Cada página (o componente) tiene su propia clase que encapsula su comportamiento y elementos.

### Configuración del Entorno

Asegúrate de tener Python y las siguientes bibliotecas instaladas:

- Selenium WebDriver
- Unittest (para ejecutar casos de prueba)

### Ejecución de Pruebas

Para ejecutar las pruebas, asegúrate de tener el controlador de Selenium correspondiente (por ejemplo, ChromeDriver) y ejecuta `orangeTest.py`.
