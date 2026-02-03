# 📚 Books to Scrape – Web Scraping Project

Este projeto tem como objetivo realizar **web scraping** do site **Books to Scrape**, coletando informações sobre livros e estruturando os dados para análise.

## 🎯 Objetivo
Extrair dados de todos os livros disponíveis no site, incluindo:
- Título
- Preço
- Avaliação (rating)
- Disponibilidade em estoque

## 🌐 Site utilizado
- https://books.toscrape.com/

## 🛠️ Tecnologias utilizadas
- Python
- Requests
- BeautifulSoup (bs4)
- Pandas
- Jupyter Notebook

## 🔄 Metodologia

1. Acesso ao site utilizando requisições HTTP
2. Identificação da estrutura HTML dos livros
3. Implementação de paginação dinâmica utilizando o botão **"next"**
4. Coleta de todos os livros em uma lista acumuladora
5. Extração e limpeza dos dados:
   - Título via atributo `title`
   - Preço convertido para `float`
   - Avaliação convertida de texto para número
   - Disponibilidade tratada com `.strip()`
6. Criação de um DataFrame com pandas
7. Exportação dos dados para CSV

## 📊 Estrutura dos dados

O dataset final contém as seguintes colunas:

| Coluna | Descrição |
|------|----------|
| title | Título do livro |
| price | Preço do livro |
| rating | Avaliação (1 a 5) |
| availability | Disponibilidade em estoque |

## 💾 Arquivo gerado
- `scraped_books.csv`

## 🚀 Resultado
Foram coletados aproximadamente **1000 livros**, cobrindo todas as páginas do site.

## 📌 Observações
Este projeto foi desenvolvido com fins educacionais, focando na prática de web scraping e estruturação de dados.
