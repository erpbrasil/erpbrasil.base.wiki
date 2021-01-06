Fechando uma nova versão:

```
bumpversion [major|minor|patch]
# Conferir se os commits feitos alteraram as coisas corretas
python setup.py clean --all sdist bdist_wheel
twine upload --skip-existing dist/*.whl dist/*.gz
git push --tags
```
