Fechando uma nova versão:

```
bumpversion [major|minor|patch]
python setup.py clean --all sdist bdist_wheel
twine upload --skip-existing dist/*.whl dist/*.gz
```
