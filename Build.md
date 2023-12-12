1. Change to a work directory like `/var/tmp`
2. Download the PR branch:
```
git clone git@github.com:ansible/ansible-content-parser.git
cd ansible-content-parser/
git checkout 'ttakamiy/skip-ansible-lint-short-option'
```
3. Make sure python3 > 3.10 and create & activate venv
```
python3 -V
python3 -m venv venv
source venv/bin/activate
```
4. Upgrade `pip` and install dependencies
```
pip install --upgrade pip
pip install -e '.[test]'
```
5. Reactivate venv
```
deactivate
source venv/bin/activate
```
6. Run `tox` to build installable images  (it also runs unit tests)
```
tox
```
7. Install the .whl file built by `tox`
```
pip install dist/ansible_content_parser-xxxxxxx-py3-none-any.whl
```
8. Reactivate venv
```
deactivate
source venv/bin/activate
```
9. Run `which ansible-content-parser` to verify it is installed in the venv
```
which ansible-content-parser
```