# ⚡ Barbearia Vintage

Site institucional de uma barbearia, em HTML/CSS/JavaScript (sem dependências, sem build).

## Estrutura

```
barbearia-site/
├── index.html       # Página principal (sessões: hero, sobre, serviços, equipe, galeria, agendamento, contato)
├── css/style.css    # Estilos responsivos
└── js/main.js       # Menu mobile, scroll, validação do formulário de agendamento
```

## Como rodar localmente

```bash
cd barbearia-site
python3 -m http.server 8000
```

Abra http://localhost:8000 no navegador.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex.: `barbearia-vintage`).
2. Empurre este código:
   ```bash
   git init
   git add .
   git commit -m "Site da Barbearia Vintage"
   git branch -M main
   git remote add origin https://github.com/<seu-usuario>/barbearia-vintage.git
   git push -u origin main
   ```
3. Em **Settings → Pages** do repositório, escolha a pasta `/ (root)` e salve.
4. O site fica disponível em `https://<seu-usuario>.github.io/barbearia-vintage/`.

## Personalizações

- **Dados da barbearia**: nome, telefone, endereço e horários estão no `index.html` (seção `footer` e `agendamento`).
- **Preços e serviços**: seção `#servicos` em `index.html`.
- **Equipe**: seção `#equipe` em `index.html`.
- **Cores**: variáveis no topo de `css/style.css` (`:root`).
