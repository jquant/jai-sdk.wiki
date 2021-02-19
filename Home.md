Welcome to the jai-sdk wiki!

Comandos para subir no TestPyPi
```
python setup.py sdist bdist_wheel
python -m twine upload --repository testpypi dist/*
```

Comandos para subir no avô (PyPi)
```
python setup.py sdist bdist_wheel
twine upload dist/*
```

Para instalar o pacote (no TestPyPi):
```
pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple jai-sdk==0.1.0
```