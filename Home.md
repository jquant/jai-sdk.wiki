Welcome to the jai-sdk wiki!

Comandos para subir no TestPypi
```
python setup.py sdist bdist_wheel
python -m twine upload --repository testpypi dist/*
```

Para instalar o pacote (no TestPypi):
```
pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple jai-sdk==0.1.0
```