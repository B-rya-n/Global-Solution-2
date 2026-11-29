# Facilita Cidadão

**Tecnologia para simplificar o acesso aos serviços públicos.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

Projeto acadêmico desenvolvido para a Global Solution 2026 da FIAP, com foco em CitizenTech, inclusão digital e acessibilidade aos serviços públicos.

[**Demonstração online**](https://global-solution-2-beta.vercel.app/) | [**Vídeo pitch**](https://youtu.be/SReZGIylUp8)

## Sobre o projeto

A dificuldade de encontrar informações claras sobre serviços públicos pode limitar o acesso da população a direitos, benefícios e atendimentos essenciais.

O Facilita Cidadão propõe uma plataforma que centraliza essas informações, organiza orientações em linguagem simples e auxilia o cidadão a identificar os documentos necessários, os canais oficiais e os locais de atendimento.

## Principais funcionalidades

### Busca de serviços públicos

- Pesquisa de serviços por necessidade ou categoria.
- Catálogo com 33 registros de serviços e orientações.
- Resultados apresentados em uma interface interativa.
- Checklist de documentos necessários.
- Orientações sobre etapas e canais oficiais de atendimento.

### Localizador de atendimento

- Consulta de unidades públicas de saúde.
- Filtros por cidade e categoria de atendimento.
- Base de estabelecimentos cadastrados no CNES.
- Cobertura das dez cidades mais populosas do Brasil e diretórios locais.
- Direcionamento para serviços externos de mapas.

### Orientador de direitos

- Consulta de informações sobre direitos e benefícios.
- Orientações organizadas por assunto.
- Direcionamento para fontes e canais oficiais.
- Interface interativa desenvolvida com React.

### Prevenção de golpes

- Informações sobre golpes e fraudes.
- Orientações preventivas.
- Recomendações sobre como proceder em situações suspeitas.

### Vestibulares

- Consulta de informações relacionadas a processos seletivos.
- Organização de orientações educacionais.
- Direcionamento para canais oficiais das instituições.

### Busca global

- Pesquisa integrada ao conteúdo das páginas.
- Consulta aos catálogos de serviços, direitos, vestibulares e unidades.
- Índice de busca gerado por um script Python.

### Acessibilidade

- Interface responsiva.
- Alto contraste.
- Ajustes de leitura.
- Leitura de conteúdo em voz alta.
- Estrutura HTML semântica.
- Orientações em linguagem simples.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| HTML5 | Estrutura semântica das páginas |
| CSS3 | Estilização e responsividade |
| JavaScript | Interatividade, filtros e busca |
| React | Componentes funcionais e gerenciamento de estado |
| Python | Geração do índice local de busca |
| CSS Grid e Flexbox | Organização dos elementos da interface |
| Git e GitHub | Versionamento e colaboração |
| Vercel | Publicação do site |

## Estrutura do projeto

```text
.
├── assets/
│   ├── css/
│   ├── img/
│   └── js/
│       └── vendor/
├── pages/
│   ├── ajuda.html
│   ├── atendimento.html
│   ├── direitos.html
│   ├── equipe.html
│   ├── Golpes.html
│   ├── guias.html
│   ├── impacto.html
│   ├── solucao.html
│   └── Vestibulares.html
├── tools/
│   └── gerar-indice-site.py
├── index.html
└── README.md
```

O projeto utiliza uma estrutura de páginas independentes, com estilos, scripts e dados organizados em arquivos próprios.

As bibliotecas React e React DOM estão incluídas localmente, permitindo a execução sem instalação de dependências ou etapa de compilação.

## Executar localmente

Clone o repositório:

```bash
git clone https://github.com/B-rya-n/Global-Solution-2.git
cd Global-Solution-2
```

Abra o arquivo `index.html` em um navegador moderno.

Também é possível utilizar a extensão Live Server do Visual Studio Code para executar o projeto por meio de um servidor local.

Não é necessário instalar dependências ou realizar uma etapa de build.

### Atualizar o índice de busca

Caso o conteúdo das páginas seja alterado, o índice local pode ser atualizado com o seguinte comando:

```bash
python tools/gerar-indice-site.py
```

No Windows, também é possível utilizar:

```powershell
py -3 tools/gerar-indice-site.py
```

O Python é necessário apenas para regenerar o índice de busca, não para executar o site.

## Objetivos de Desenvolvimento Sustentável

| ODS | Relação com o projeto |
| --- | --- |
| ODS 3 — Saúde e bem-estar | Facilitar a localização de serviços públicos de saúde |
| ODS 10 — Redução das desigualdades | Promover o acesso à informação e aos direitos |
| ODS 11 — Cidades e comunidades sustentáveis | Aproximar os cidadãos dos serviços públicos disponíveis |

## Fontes e referências

A plataforma utiliza informações e orientações provenientes de fontes oficiais, incluindo:

- [Portal Gov.br](https://www.gov.br/)
- [Ministério da Saúde](https://www.gov.br/saude/)
- [Cadastro Nacional de Estabelecimentos de Saúde — CNES](https://cnes.datasus.gov.br/)
- [Instituto Brasileiro de Geografia e Estatística — IBGE](https://www.ibge.gov.br/)
- [PNAD Contínua TIC 2025 — Inclusão digital](https://agenciadenoticias.ibge.gov.br/agencia-noticias/2012-agencia-de-noticias/noticias/47408-proporcao-de-usuarios-da-internet-no-pais-ultrapassou-90-da-populacao-de-10-anos-ou-mais-em-2025)

A base nacional de unidades de atendimento utiliza dados do Ministério da Saúde atualizados em 14/11/2026.

## Privacidade e limitações

- O site não exige cadastro, senha ou CPF.
- As respostas dos formulários são processadas no navegador.
- Não há backend ou banco de dados remoto.
- Links externos e permissões de localização estão sujeitos às regras dos respectivos serviços.
- Informações sobre benefícios, horários, editais e disponibilidade de atendimento podem sofrer alterações.
- A plataforma não substitui os canais oficiais de atendimento.

O Facilita Cidadão é um projeto acadêmico independente, sem vínculo institucional com órgãos governamentais.

## Equipe de desenvolvimento

- Renato Bryan Severiano Reis Oliveira
- Abner Vinicius Ferreira Botura
- [Vinicius Martins Dalpissol](https://github.com/VinasDpz)

---

Projeto acadêmico — Engenharia de Software | FIAP | Global Solution 2026
