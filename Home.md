# 🎓 ConectaSI — Plataforma Acadêmica e Profissional

Bem-vindo à Wiki oficial do **ConectaSI**! Esta documentação apresenta a visão geral do projeto, seus objetivos, as tecnologias previstas e a organização dos módulos planejados para a primeira etapa (P1).

---

## 📌 1. Visão Geral do Projeto

O **ConectaSI** é uma plataforma web acadêmica e profissional voltada aos alunos e professores do curso de Tecnologia em Sistemas para Internet da FATEC.

O projeto tem como objetivo centralizar materiais de estudo, atividades, avisos acadêmicos e oportunidades de estágio em um único ambiente digital, facilitando o acesso às informações e contribuindo para a organização da rotina acadêmica.

### 👥 Integrantes do Projeto

- **Marilene dos Santos Romão Costa**
- **Reginaldo Luiz Formoso Junior**

---

## 🎯 2. O Problema e a Oportunidade

Durante a rotina acadêmica, alunos e professores podem precisar acessar informações distribuídas entre diferentes canais, como e-mails, grupos de mensagens, ambientes virtuais e serviços de armazenamento em nuvem. Essa dispersão pode dificultar a localização dos materiais e o acompanhamento das atividades e dos comunicados.

O ConectaSI propõe reunir essas informações em uma única plataforma, oferecendo os seguintes recursos:

- **Centralização de conteúdos:** organização de materiais didáticos, apostilas, livros, atividades e avisos acadêmicos.
- **Organização dos estudos:** acesso às disciplinas, consulta de tarefas e acompanhamento de prazos.
- **Conexão com o mercado de trabalho:** divulgação de oportunidades de estágio relacionadas à área de Tecnologia da Informação.
- **Facilidade de navegação:** interface organizada e intuitiva, planejada para diferentes dispositivos.

---

## 🛠️ 3. Arquitetura e Tecnologias

Para a construção da interface do protótipo da P1, está prevista uma estrutura baseada em tecnologias web, com organização modular e padronização visual.

- **HTML5 semântico:** estruturação do conteúdo das páginas, favorecendo a organização e a acessibilidade.
- **CSS3:** definição dos estilos, cores, espaçamentos e layouts, utilizando recursos como Flexbox e CSS Grid quando necessário.
- **Git:** controle de versão do código-fonte.
- **GitHub:** hospedagem do repositório do projeto e gerenciamento da documentação por meio da Wiki.

A proposta é manter uma estrutura organizada, facilitando futuras melhorias e a implementação de novas funcionalidades.

---

## 📂 4. Mapeamento das Páginas (Módulos do Sistema)

A estrutura proposta para o ConectaSI está organizada em sete páginas principais:

| Página | Arquivo | Descrição |
| :--- | :--- | :--- |
| **Início** | `index.html` | Página principal com resumo das informações acadêmicas e avisos recentes. |
| **Disciplinas** | `disciplinas.html` | Área destinada à consulta das disciplinas e de informações relacionadas ao andamento dos estudos. |
| **Materiais** | `materiais.html` | Espaço para organização e consulta de materiais didáticos por disciplina. |
| **Atividades** | `atividades.html` | Área para consulta de tarefas acadêmicas, prazos e situações de entrega. |
| **Avisos** | `avisos.html` | Mural para divulgação de comunicados acadêmicos de professores e coordenação. |
| **Vagas de Estágio** | `estagios.html` | Área para divulgação de oportunidades de estágio, incluindo requisitos e informações sobre as vagas. |
| **Perfil** | `perfil.html` | Página destinada à visualização e ao gerenciamento dos dados cadastrais e acadêmicos do usuário. |

---

## 💻 5. Padrão de Componentes e Menu Lateral

Para manter a consistência visual e facilitar a navegação, o projeto prevê um menu lateral padronizado entre as páginas. Esse menu permite acessar os principais módulos da plataforma.

Exemplo de estrutura HTML para o menu:

```html
<aside class="sidebar">
    <div class="logo-area">
        <h2>🎓 ConectaSI</h2>
    </div>

    <nav class="menu-nav">
        <span class="menu-category">MENU</span>
        <a href="index.html">Início</a>
        <a href="disciplinas.html">Disciplinas</a>
        <a href="materiais.html">Materiais</a>
        <a href="atividades.html">Atividades</a>
        <a href="avisos.html">Avisos</a>
        <a href="estagios.html">Vagas de Estágio</a>

        <span class="menu-category">OUTROS</span>
        <a href="perfil.html">Perfil</a>
    </nav>
</aside>
