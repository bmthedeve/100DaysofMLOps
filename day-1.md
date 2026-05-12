```bash
cd /root/code

python3 -m venv ml-env

source ml-env/bin/activate

pip install numpy pandas scikit-learn matplotlib

pip freeze > /root/code/requirements.txt
```