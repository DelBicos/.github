<p align="center">
  <img src="assets/banner.svg" alt="DelBicos: o bico certo, pertinho de você" width="100%">
</p>

<p align="center">
  <a href="https://delbicos.com.br"><img src="https://img.shields.io/badge/▶_Abrir_o_app-FC8200?style=for-the-badge" alt="Abrir o app"></a>
  <a href="https://docs.delbicos.com.br"><img src="https://img.shields.io/badge/Guia_de_uso-005A93?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Guia de uso"></a>
  <img src="https://img.shields.io/badge/status-em_desenvolvimento-FFE3BF?style=for-the-badge&labelColor=0A4C7A" alt="Status: em desenvolvimento">
</p>

<br>

## 🏘️ O que é o DelBicos

**DelBicos** (Delivery de Bicos) aproxima quem precisa de um serviço de quem sabe fazer, **na mesma vizinhança**.

Profissionais informais têm dificuldade para conseguir clientes perto de onde atuam. E quem acabou de se mudar não sabe em quem confiar para um conserto em casa. O DelBicos junta essas duas pontas em um app para **Android, iOS e web**.

<table>
  <tr>
    <th width="50%">🙋 Para quem contrata</th>
    <th width="50%">🧰 Para quem trabalha</th>
  </tr>
  <tr valign="top">
    <td>
      🔎 Busca por categoria, serviço e dia<br>
      📅 Agendamento e pagamento no app<br>
      💬 Chat com o profissional<br>
      📍 Acompanhamento do atendimento<br>
      ⭐ Avaliação depois do serviço
    </td>
    <td>
      🗂️ Painel com a agenda do dia<br>
      🏠 Clientes perto de onde já atua<br>
      ✅ Check-in do atendimento<br>
      💬 Conversa direta com o cliente<br>
      🏅 Reputação construída pelas avaliações
    </td>
  </tr>
</table>

> 🦉 Tem dúvida? A **corujinha**, no canto de todas as páginas, abre o assistente. Ele responde até para quem ainda não entrou na conta, mostra o serviço certo e indica a página do [guia de uso](https://docs.delbicos.com.br) que explica o passo a passo.<br>
> 📘 O [guia de uso](https://docs.delbicos.com.br) ensina cada tarefa, para quem contrata e para quem trabalha.<br>
> 🎨 Temas **claro**, **escuro** e de **alto contraste**.

<br>

## 🌱 Por que isso importa

| 🌍 | 🤝 | 🏡 | 🛡️ |
| :---: | :---: | :---: | :---: |
| **Menos deslocamento**<br><sub>trajetos curtos, menos emissão de gases</sub> | **Mais renda local**<br><sub>demanda para profissionais da comunidade</sub> | **Bairro mais vivo**<br><sub>mais gente no consumo de serviços locais</sub> | **Mais confiança**<br><sub>histórico e avaliações de cada atendimento</sub> |

<br>

## 🎬 Veja em ação

<p align="center">
  <img src="https://github.com/DelBicos/frontend/raw/main/assets/delbicos_pitch_HD.gif" alt="Vídeo pitch do DelBicos" width="85%">
</p>

<details>
  <summary><b>👀 Ver os fluxos do app</b></summary>
  <br>
  <table>
    <tr>
      <td align="center" colspan="2"><img src="assets/nav-agendamento.gif" alt="Agendamento de ponta a ponta: serviço e dia, profissional e horário, pagamento, aceite, deslocamento com mapa e GPS, check-in e atendimento" width="100%"><br><sub>📅 Agendamento de ponta a ponta: pedido, pagamento, aceite do profissional, mapa com GPS em tempo real, código de check-in e atendimento em andamento</sub></td>
    </tr>
    <tr>
      <td align="center" width="50%"><img src="assets/nav-busca.gif" alt="Busca pelo que você precisa" width="100%"><br><sub>🔎 Busca pelo que você precisa</sub></td>
      <td align="center" width="50%"><img src="assets/nav-assistente.gif" alt="Assistente" width="100%"><br><sub>🦉 Assistente, também para quem não entrou</sub></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/nav-area-cliente.gif" alt="Área do cliente" width="100%"><br><sub>🙋 Área do cliente</sub></td>
      <td align="center"><img src="assets/nav-painel-profissional.gif" alt="Painel do profissional" width="100%"><br><sub>🧰 Painel do profissional</sub></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/nav-login.gif" alt="Login" width="100%"><br><sub>🔐 Login</sub></td>
      <td align="center"><img src="assets/nav-temas.gif" alt="Temas claro, escuro e alto contraste" width="100%"><br><sub>🎨 Temas claro, escuro e alto contraste</sub></td>
    </tr>
  </table>
</details>

<br>

## 🧩 Como as peças se conectam

```mermaid
flowchart LR
  U(["🙋 Cliente<br>🧰 Profissional"]) --> APP["📱 App<br>Expo · React Native"]
  APP <-->|REST| API["⚙️ API<br>Node · Express"]
  APP <-.->|Socket.io| API
  API --> PG[("🐘 PostgreSQL<br>negócio")]
  API --> MG[("🍃 MongoDB<br>chat e logs")]
  API --> NLP["🧠 Serviço de PLN<br>Python · FastAPI"]
  API --> ST["💳 Stripe<br>pagamentos"]
  API -.->|lê o índice| DOCS["📘 Guia de uso<br>docs.delbicos.com.br"]

  classDef orange fill:#FC8200,stroke:#D07100,color:#000
  classDef blue fill:#005A93,stroke:#003366,color:#fff
  classDef db fill:#FFE3BF,stroke:#FC8200,color:#000
  class U orange
  class PG,MG db
  class APP,API,NLP,ST,DOCS blue
```

<br>

## 🌐 Onde está no ar

```mermaid
flowchart LR
  V(["🙋 Visitante"]) --> CF["☁️ Cloudflare<br>DNS · HTTPS · proteção"]
  CF -->|delbicos.com.br| W{"Worker de<br>failover"}
  W -->|1º| AZ["Azure<br>produção · main"]
  W -.->|se o Azure falhar| VC["Vercel + Render<br>produção · main"]
  CF -->|stag.delbicos.com.br| ST["Azure<br>homologação · stag"]
  CF -->|docs.delbicos.com.br| DC["Azure<br>guia de uso"]

  classDef orange fill:#FC8200,stroke:#D07100,color:#000
  classDef blue fill:#005A93,stroke:#003366,color:#fff
  classDef soft fill:#FFE3BF,stroke:#FC8200,color:#000
  class V,CF orange
  class W soft
  class AZ,VC,ST,DC blue
```

- **Produção** em [delbicos.com.br](https://delbicos.com.br): a Cloudflare serve o Azure e, se ele cair, a cópia da Vercel, sem mudar o endereço.
- **Homologação** em [stag.delbicos.com.br](https://stag.delbicos.com.br): cada mudança passa por aqui antes de chegar à produção.
- **Guia de uso** em [docs.delbicos.com.br](https://docs.delbicos.com.br): também é a base de conhecimento do assistente.

O fluxo é PR para a `stag` e release da `stag` para a `main`. Um ambiente novo entra como mais um destino na Cloudflare. O desenho completo está no [README do repositório docs](https://github.com/DelBicos/docs#-ambientes-e-infraestrutura).

🏗️ **Infraestrutura como código:** os recursos do Azure (API, bancos, Speech e as storages dos sites) estão descritos em arquivos Bicep, na pasta `infra/` de cada repositório. Antes de mudar algo, o `what-if` mostra a diferença entre o arquivo e o que está no ar.

🗺️ **Trajeto de teste:** para demonstrar o acompanhamento em tempo real, o workflow **Iniciar trajeto de teste**, no [Actions do backend](https://github.com/DelBicos/backend/actions/workflows/simulate-trajectory.yml), leva um profissional de teste do Panorâmico Shopping até a Fatec Votorantim em 1 minuto. O local do agendamento passa a ser a Fatec, e a chegada é registrada pela API, como no app do profissional. Quem está logado como o cliente do agendamento acompanha tudo no mapa.

<p align="center">
  <img src="assets/nav-trajeto.gif" alt="Mapa do cliente: a corujinha do profissional anda até a Fatec Votorantim e o app mostra Prestador no local" width="85%"><br>
  <sub>🗺️ Tela do cliente durante o trajeto de teste em stag: distância caindo até "Prestador no local!"</sub>
</p>

<br>

## 📦 Repositórios

<table>
  <tr>
    <td align="center" width="33%">
      <h3>📱<br><a href="https://github.com/DelBicos/frontend">frontend</a></h3>
      App Expo (React Native) para Android, iOS e web, e o Bicep das storages do site
    </td>
    <td align="center" width="33%">
      <h3>⚙️<br><a href="https://github.com/DelBicos/backend">backend</a></h3>
      API, tempo real, serviço de PLN do chatbot e o Bicep da API e dos bancos
    </td>
    <td align="center" width="33%">
      <h3>📚<br><a href="https://github.com/DelBicos/docs">docs</a></h3>
      <a href="https://docs.delbicos.com.br">Guia de uso</a>, entregas das disciplinas e apresentações
    </td>
  </tr>
</table>

<br>

## 🛠️ Tecnologias

| Área | Ferramentas |
| :-- | :-- |
| **📱 App** | ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Zustand](https://img.shields.io/badge/Zustand-007ACC?style=for-the-badge&logo=React&logoColor=white) ![MaterialUI](https://img.shields.io/badge/Material%20UI-007FFF?style=for-the-badge&logo=mui&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) |
| **📲 Nativo** | ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white) ![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-0095D5?&style=for-the-badge&logo=kotlin&logoColor=white) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![Swift](https://img.shields.io/badge/swift-F54A2A?style=for-the-badge&logo=swift&logoColor=white) ![Objective-C](https://img.shields.io/badge/OBJECTIVE--C-%233A95E3.svg?style=for-the-badge&logo=apple&logoColor=white) |
| **⚙️ API** | ![Node](https://img.shields.io/badge/Node%20js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express%20js-000000?style=for-the-badge&logo=express&logoColor=white) ![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white) |
| **🗄️ Dados** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white) |
| **🚀 Entrega e testes** | ![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logoColor=white) ![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=for-the-badge&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white) ![Eleventy](https://img.shields.io/badge/Eleventy-222222?style=for-the-badge&logo=eleventy&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=Postman&logoColor=white) ![Git](https://img.shields.io/badge/GIT-E44C30?style=for-the-badge&logo=git&logoColor=white) ![VS Code](https://img.shields.io/badge/Vscode-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white) |
| **🎨 Design** | ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white) ![Penpot](https://img.shields.io/badge/Penpot-000000?style=for-the-badge&logo=penpot&logoColor=white) ![Gimp](https://img.shields.io/badge/gimp-5C5543?style=for-the-badge&logo=gimp&logoColor=white) ![Inkscape](https://img.shields.io/badge/Inkscape-000000?style=for-the-badge&logo=Inkscape&logoColor=white) |

<br>

## 👥 Quem faz

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/fershibli"><img src="https://github.com/fershibli.png?size=200" width="110" alt="Fernando Chibli"><br><b>Fernando Chibli</b></a><br>
      <sub>CTO e Desenvolvedor FullStack</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/douglaswenzel"><img src="https://github.com/douglaswenzel.png?size=200" width="110" alt="Douglas Wenzel"><br><b>Douglas Wenzel</b></a><br>
      <sub>Scrum Master e Desenvolvedor FullStack</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/isabelmaito"><img src="https://github.com/isabelmaito.png?size=200" width="110" alt="Isabel Maito"><br><b>Isabel Maito</b></a><br>
      <sub>Designer e Desenvolvedora FullStack</sub>
    </td>
  </tr>
</table>

<br>

<p align="center">
  <sub>🧡 Feito ao longo de seis semestres de Projeto Interdisciplinar · <a href="https://delbicos.com.br">delbicos.com.br</a> · <a href="https://docs.delbicos.com.br">docs.delbicos.com.br</a></sub>
</p>
