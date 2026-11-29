# Achei Aqui

Portal web para registro e consulta de itens achados e perdidos. O sistema traz transparência no processo de devolução e usa Inteligência Artificial para sugerir a categoria dos itens e ajudar a CAE a comparar itens perdidos e encontrados. A CAE sempre confirma a correspondência.

## Tecnologias

O projeto utiliza Python, FastAPI, SQLAlchemy e Supabase no backend. O frontend é construído com HTML, CSS e JavaScript. A inteligência artificial sugere categorias e dá uma nota (alta, média ou baixa) às possíveis correspondências já filtradas por regras. Quando a CAE confirma uma delas, quem perdeu o item recebe um aviso por e-mail, se tiver pedido.

## Como rodar pela primeira vez

Abra o seu terminal para clonar o repositório e configurar o backend.

git clone https://github.com/vilasbtw/acheiaqui.git
cd C:/acheiaqui/backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload

Abra um novo terminal para iniciar o frontend.

cd C:\Pagani\acheiaqui\frontend
python -m http.server 5500

Acesse o endereço localhost:5500 no seu navegador.

## Como rodar pela segunda vez

Para rodar o projeto novamente em outras ocasiões, o processo é mais curto.

No terminal do backend, execute os comandos de ativação.

cd C:\Pagani\acheiaqui\backend
venv\Scripts\activate
uvicorn app.main:app --reload

Em outro terminal, inicie o servidor do frontend.

cd C:\Pagani\acheiaqui\frontend
python -m http.server 5500

Acesse o endereço localhost:5500 no seu navegador.

## Licença

Copyright 2026 Kaique Vilas Boa, Kauany das Graças e Evelyn Theodoro.

Este projeto está licenciado sob a [Apache License 2.0](LICENSE). Os créditos estão no arquivo [NOTICE](NOTICE). As bibliotecas de terceiros mantêm as próprias licenças. A licença não concede direitos sobre o nome, a marca ou o logotipo do IFSP.
