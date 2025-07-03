# 📚 Nome do Projeto  
**Snowballing Foward com Triagem Automatizada de Artigos Científicos com Apoio de LLM**

---

## ✨ Breve Descrição

Este projeto tem como principal objetivo facilitar o processo de triagem de artigos científicos em revisões sistemáticas, usando técnicas de inteligência artificial baseadas em modelos de linguagem (LLMs).

### 🔧 Funcionalidades principais:
- Importação automática de artigos via API do [Semantic Scholar](https://www.semanticscholar.org/) a partir do DOI de um artigo semente
- Exibição e marcação de artigos como **"Incluir"**, **"Excluir"** ou **"Talvez"**
- Revisão manual de artigos incluídos
- Aplicação automatizada de **critérios de inclusão e exclusão** com auxílio de LLM
- Exportação dos resultados da triagem em formato CSV

### 👥 Público-alvo:
O sistema foi concebido para atender prioritariamente:
- **Pesquisadores** e **estudantes de pós-graduação** envolvidos com **revisões sistemáticas**
- Possíveis áreas de atuação: **Ciência da Computação**, **Engenharia de Software**, **Educação**, entre outras

### 🧪 Natureza do Programa:
- Prova de conceito funcional com interface Web
- Pode ser expandida como uma ferramenta completa
- Funciona localmente ou pode ser hospedada gratuitamente (ex: Render, Vercel)

### ⚠️ Ressalvas:
- Os dados da triagem são armazenados apenas no `localStorage` do navegador (não há backend persistente por padrão)
- A qualidade da triagem assistida por IA depende do modelo LLM usado (ex: GPT-4 via API)
- Pode apresentar limitações em dispositivos móveis ou navegadores desatualizados

# 🔭 Visão de Projeto

Esta seção apresenta cenários de uso e desenvolvimento que expressam a intenção original do projeto e ajudam usuários e colaboradores a interpretar corretamente o comportamento esperado do sistema. Eles servem como guia tanto para o uso correto da aplicação quanto para sua evolução ao longo do tempo.

---

## ✅ Cenário Positivo 1 – Triagem eficiente com apoio de LLM

**Contexto:**  
Uma pesquisadora da área de Engenharia de Software está realizando uma revisão sistemática e precisa triar rapidamente 200 artigos recuperados de buscas em bases acadêmicas.

**Ação:**  
Ela importa os artigos via API do Semantic Scholar, marca os que deseja incluir e, em seguida, aplica critérios com apoio de um modelo LLM. O sistema fornece sugestões de decisão para cada artigo com base nos critérios fornecidos.

**Resultado esperado:**  
A pesquisadora realiza a triagem inicial e a aplicação de critérios com agilidade, sentindo que economizou tempo e teve suporte útil nas decisões difíceis.

**Intenção de projeto:**  
Demonstrar como o uso de IA pode auxiliar revisões sistemáticas com transparência e sem substituir o julgamento humano.

---

## ✅ Cenário Positivo 2 – Uso em disciplina acadêmica

**Contexto:**  
Um professor de metodologia científica quer ensinar estudantes de mestrado a fazer revisões sistemáticas.

**Ação:**  
Ele utiliza o sistema com sua turma em uma atividade prática, mostrando como marcar artigos e como aplicar critérios de inclusão/exclusão com o apoio de LLMs.

**Resultado esperado:**  
Os estudantes compreendem melhor o processo de triagem e ganham familiaridade com ferramentas de apoio à pesquisa científica.

**Intenção de projeto:**  
Ampliar o acesso a práticas metodológicas rigorosas com apoio tecnológico em contextos educacionais.

---

## ❌ Cenário Negativo 1 – Falha por dependência do `localStorage`

**Contexto:**  
Uma usuária inicia a triagem em um navegador, mas fecha a aba sem exportar os dados.

**Ação:**  
Ao retornar no dia seguinte, percebe que todas as marcações feitas foram perdidas.

**Resultado observado:**  
Frustração por perda de trabalho devido ao armazenamento apenas local.

**Lição para evolução:**  
Futuramente, deve-se permitir login e salvamento em nuvem ou exportação automática periódica.

---

## ❌ Cenário Negativo 2 – Mau uso da IA sem critérios claros

**Contexto:**  
Um usuário decide aplicar o LLM sem definir critérios de inclusão ou exclusão adequados.

**Ação:**  
Ele envia todos os artigos diretamente para o LLM e aceita as respostas sem revisão.

**Resultado observado:**  
As decisões do LLM parecem arbitrárias ou incoerentes, comprometendo a qualidade da triagem.

**Lição para evolução:**  
É importante alertar o usuário que o LLM deve ser usado como apoio, e não como substituto do raciocínio científico. Sugestão de adicionar mensagens orientativas ou validação mínima de critérios.

---


# 📄 Documentação Técnica do Projeto

## 📌 Especificação de Requisitos do Software

---

## ✅ 1. Requisitos Funcionais (RF)

**RF01 – Importação de Artigos**  
O sistema deve permitir a importação automática de artigos científicos a partir do DOI de um artigo semente, via API do Semantic Scholar.

**RF02 – Exibição de Artigos**  
O sistema deve exibir os artigos em uma interface paginada, mostrando título, autores, ano, venue e abstract.

**RF03 – Classificação Manual**  
O usuário deve poder classificar cada artigo como **"Incluir"**, **"Excluir"** ou **"Talvez"**.

**RF04 – Armazenamento Temporário**  
O sistema deve armazenar as classificações do usuário em `localStorage`, para persistência local durante a sessão.

**RF05 – Revisão de Artigos Incluídos**  
O sistema deve oferecer uma interface para revisar apenas os artigos marcados como **"Incluir"**.

**RF06 – Aplicação de Critérios**  
O sistema deve permitir ao usuário definir critérios de inclusão e exclusão, e aplicar esses critérios aos artigos selecionados.

**RF07 – Apoio com LLM**  
O sistema deve permitir o envio de artigos e critérios para um **LLM (via API interna)**, para sugerir decisões de inclusão ou exclusão.

**RF08 – Exportação de Resultados**  
O sistema deve permitir exportar os artigos incluídos após a aplicação dos critérios, em formato **JSON ou CSV**.

---

## ⚙️ 2. Requisitos Não-Funcionais (RNF)

**RNF01 – Usabilidade**  
A interface deve ser simples, intuitiva e responsiva, facilitando a triagem por usuários não técnicos.

**RNF02 – Desempenho**  
A aplicação deve carregar a lista de artigos em menos de **2 segundos** para até **100 artigos por página**.

**RNF03 – Persistência Local**  
Os dados de triagem devem ser armazenados no navegador usando `localStorage`, garantindo que o usuário não perca dados ao navegar entre páginas.

**RNF04 – Compatibilidade**  
O sistema deve funcionar nos principais navegadores modernos (**Chrome, Firefox, Edge**).

**RNF05 – Escalabilidade**  
O sistema deve permitir fácil substituição do modelo LLM ou integração com novos modelos via API.

**RNF06 – Deploy Gratuito**  
A aplicação deve poder ser hospedada em plataformas gratuitas como **Render** ou **Vercel**, sem exigir infraestrutura complexa.

**RNF07 – Privacidade**  
Os dados dos artigos não devem ser enviados para terceiros fora do escopo do processamento local ou do modelo LLM configurado.
