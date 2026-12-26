# ♻️ Eco Ciclo 360°

> Transformando o resíduo da construção em riqueza para o Tocantins.

Protótipo criado para o Hackathon FIETO. O Eco Ciclo conecta obras, indústrias, cooperativas e transportadores: o que sobra em uma obra é registrado, vendido, coletado e transformado em um novo material. Todas as telas usam **dados de demonstração**.

## 📸 Telas

> Prints feitos com o projeto rodando localmente. Os números são de demonstração.

**Página de apresentação**

![Página de apresentação](docs/screenshots/01-inicio.png)

<table>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/02-painel.png" alt="Painel com resíduos, economia e CO₂ evitado"><br><sub>Painel com resíduos, economia e CO₂ evitado</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/03-inventario.png" alt="Inventário de resíduos"><br><sub>Inventário de resíduos</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/04-marketplace.png" alt="Marketplace de materiais reciclados e sobras"><br><sub>Marketplace de materiais reciclados e sobras</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/05-logistica.png" alt="Coletas em andamento e empresas parceiras"><br><sub>Coletas em andamento e empresas parceiras</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/06-reciclagem.png" alt="Transformação de resíduos em novos produtos"><br><sub>Transformação de resíduos em novos produtos</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/07-relatorios-esg.png" alt="Relatórios ESG e certificados de destinação"><br><sub>Relatórios ESG e certificados de destinação</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/08-demonstracao.png" alt="Demonstração guiada em 5 etapas"><br><sub>Demonstração guiada em 5 etapas</sub></td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top"><img src="docs/screenshots/09-celular.png" alt="No celular" width="210"><br><sub>No celular</sub></td>
</tr>
</table>

## ✨ Funcionalidades

- **Inventário** de resíduos por classe, quantidade e situação.
- **Marketplace circular** para comprar e vender sobras e reciclados.
- **Logística** com coletas, motoristas e parceiros.
- **Reciclagem**, da entrada da matéria-prima ao produto pronto.
- **Relatórios ESG** com certificados de destinação.
- **Demonstração guiada:** captura, inventário, marketplace, logística e transformação.
- Modo claro e escuro.

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | React 19, Tailwind CSS |
| Animações | Framer Motion |
| Base | Vite 7 e React Router 7 |

## 🚀 Como rodar

Pré-requisito: Node.js 20 ou superior.

```bash
git clone https://github.com/maxpowernet/hackathon-fieto.git
cd hackathon-fieto
npm install
npm run dev
```

O endereço padrão é `http://localhost:5173`.

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Gera a versão de produção |
| `npm run preview` | Abre a versão de produção localmente |
| `npm run lint` | Verifica o código |

## 🗄️ Dados

Não usa banco de dados. A identificação de resíduo por foto e o mapa de rotas são simulados.

## 📁 Estrutura

```text
hackathon-fieto/src/
├── pages/
│   ├── LandingPage.jsx
│   ├── DemoPage.jsx
│   └── dashboard/    painel, inventário, marketplace, logística...
├── components/       apresentação e layout
└── layouts/
```

## 👤 Autor

Desenvolvido por **[Max Eldon](https://github.com/maxpowernet)**.
