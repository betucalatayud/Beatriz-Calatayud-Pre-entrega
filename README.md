Proyecto de Automatizacion de SAUCEDEMO

Autora : Calatayud Mirta Beatriz

Proposito del proyecto:
    Este proyecto tiene como objetivo la automatización de pruebas funcionales utilizando Selenium WebDriver y pytest.

    La automatización permite: a- Reducir errores manuales. b-Ejecutar pruebas repetitivas rápidamente. c- Validar el correcto funcionamiento del sistema.

Tecnologías utilizadas
    Python.
    Selenium WebDriver.
    pytest.
    ChromeDriver.
    Estructura modular con helpers.

Como instalar las dependencias.
    pip install requirements.txt

Como ejecutar las pruebas.
    Desde la raíz del proyecto ejecutar: pytest
    Para ver más detalle en la ejecución:   pytest -V

Ejemplo de uso:
El proyecto utiliza funciones reutilizables como el login:

    from utils.helpers import login
    from selenium.WebDriver.common.by import By

    def test_catalogo_productos(driver):
        login(driver,"standard_user", "secret_sauce")
        title = driver.find_element (By.CLASS_NAME, "title").text
        assert title == "Products"

Requisitos adicionales
    Tener instalado Google Chrome
    Tener el ChromeDriver compatible con la version del navegador
    Agregar ChromeDriver al Path o configurarlo en el proyecto.


Estructura:
    test/
        test_saucedemo.py

    utils/
        helpers.py

    conftest.py
    README.md
    report.html
    requirements.txt

test/: contiene los casos de prueba.
utils/helpers.py: funciones reutilizables (ej.login)
conftest.py: configuracio  de pytest (fixtures, driver, etc)
requirement.txt: dependencias del proyecto.
report.html : muestra resultados de las pruebas, evidencias. Resumen del estado general del testing.
README.md : Explica el proposito, tecnologías usadas, instalacion de dependencias y como ejecutar las pruebas.



