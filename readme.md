# 3º Criar o ambiente virtual .env

python3 -m venv .venv

# 4º Ativar o ambiente virtual

.venv/bin/activate

ou

.source .venv/bin/activate

# 5º Iniciar o vercionamento no projeto. Git 

Digite no terminal do projeto:

git init 

# 6º Instalar as dependencias do projeto --- existentes no requirements.txt 


pip install -r requirements.txt

Ps. Após essa instalação é recomendável instalar as principais atualizações para preservar as integridade e funcionalidades sempre atualizadas. Assim:

pip install --upgrade pip
pip install --upgrade streamlit pandas numpy

# 7º Criar o arquivo chamado .gitignore. Dentro dele escreva:
