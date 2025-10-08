## Instruções Simples de Instalação e Execução

1. Instale o Node.js (https://nodejs.org/) se ainda não tiver.
2. Abra o terminal (PowerShell) e vá até a pasta do backend:
	```
	cd Backend
	```
3. Instale as dependências:
	```
	npm install
	```
4. Inicie o servidor:
	```
	node server.js ou npm start
	```
5. A aplicação estará rodando em: `http://localhost:3000`
6. Para enviar arquivos, faça uma requisição POST para `http://localhost:3000/upload` usando multipart/form-data com o campo: `meusArquivos` caso for realizar teste no postman ou insomnia.

7. Abra o arquivo `frontend_atividade.html` no seu navegador

8. Clique no botão de `Escolher Ficheiro` para selecionar os arquivos

9. Selecione as imagens desejadas, desde que possuam menos de 5mb e não ultrapassando o limite de 10 imagens

10. ao selecionar multiplas imagens, utilize a tecla `Shift` ou `Ctrl` para escolher as imagens e enviar de umas vez