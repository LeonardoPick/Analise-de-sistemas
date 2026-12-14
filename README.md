# CondoApp — Sistema de Gestão e Comunicação para Condomínios

Aplicação web desenvolvida para centralizar a comunicação, os serviços internos e a administração de um condomínio, oferecendo fluxos distintos para moradores e administradores.

## Captura de Tela

![Tela de autenticação do CondoApp](docs/preview.png)

## Funcionalidades

- **Autenticação por Perfil**: Tela de login com acesso diferenciado para perfil de morador (`morador` / `123`) e perfil administrativo (`admin` / `admin`).
- **Feed do Condomínio**: Mural de publicações, avisos e comunicados oficiais, com menu flutuante para criação de novos posts, alertas e avisos.
- **Explorar e Serviços**: Diretório de moradores, catálogo de serviços e marketplace interno do condomínio, com visualização de perfil e envio direto de mensagens.
- **Mensagens Diretas**: Janela de chat integrada para comunicação entre moradores e administração.
- **Reservas e Eventos**: Área dedicada à organização de reservas de espaços comuns e acompanhamento de eventos do condomínio.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Estrutura completa da aplicação em página única (SPA), contendo a tela de login, cabeçalho, navegação por abas, feed, seções de exploração, reservas, chat e formulários modais. |
| `style.css` | Definição de estilos visuais em tema escuro, cartões, formulários, barras de navegação e responsividade. |
| `script.js` | Lógica de interface e estado da aplicação: autenticação, troca de abas, renderização dinâmica do feed, avisos, chat, perfis, serviços e marketplace. |

## Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript (Vanilla JS com manipulação de DOM)

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/LeonardoPick/Analise-de-sistemas.git
```

2. Abra o arquivo `index.html` diretamente no navegador ou utilize um servidor local:

```bash
python -m http.server 8080
```

3. Utilize as credenciais de teste exibidas na tela de login para explorar os perfis de morador e administrador.
