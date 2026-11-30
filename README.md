# 🎬 Projeto Prático de PLN [2026-Q3] — Cine Inteligente TMDB

**Disciplina:** Processamento de Linguagem Natural [2026.Q3] — UFABC (CMCC)  
**Docente:** Prof. Alexandre Donizeti Alves  
**Autor:** Luiz Gabriel Silva Rivera  

---

## 📌 Sobre o Projeto

Este repositório contém o **Projeto Prático** desenvolvido para a disciplina de Processamento de Linguagem Natural da UFABC. O projeto integra a **API pública do The Movie Database (TMDB)** ao framework **LangChain** e ao Grande Modelo de Linguagem **Google Gemini (`gemini-3.5-flash-lite`)** para realizar curadoria, análise crítica estruturada e recomendação semântica de filmes.

* 📓 **Notebook Principal:** [`2026_Q3_PLN_PROJETO_PRÁTICO.ipynb`](./2026_Q3_PLN_PROJETO_PR%C3%81TICO.ipynb)

---

## 🛠️ Tecnologias, LLM e API Utilizados

* **Framework Principal:** [LangChain](https://python.langchain.com/) (`langchain`, `langchain-core`, `langchain-google-genai`, `langchain-text-splitters`)
* **Grande Modelo de Linguagem (LLM):** Google Gemini — `gemini-3.5-flash-lite` ([Documentação Oficial](https://ai.google.dev/gemini-api/docs))
* **Modelo de Embeddings:** Google Gemini — `models/gemini-embedding-001`
* **API de Dados:** The Movie Database (TMDB) API v3 ([Documentação Oficial](https://developer.themoviedb.org/docs/getting-started))

---

## 🧠 Técnicas de PLN Implementadas

1. **Classificação de Textos, Análise de Sentimentos Baseada em Aspectos (ABSA) e Detecção de Emoções (`Pydantic` + `.with_structured_output()`):**
   * **Classificação de Sinopses (`ClassificacaoSinopse`):** Classificação em lote (`.batch()`) de sinopses oficiais em português extraídas do TMDB, identificando categoria temática, tom narrativo, emoção predominante, complexidade conceitual da trama (1 a 5), palavras-chave e público recomendado.
   * **Análise de Sentimentos e Emoções em Resenhas (`AnaliseResenhaTMDB`):** Extração estruturada sobre críticas reais de usuários do TMDB, classificando sentimento geral (`positivo`, `negativo`, `neutro`, `misto`), emoção predominante, intensidade emocional (1 a 5), detecção automática de *spoilers* e sentimento por aspecto cinematográfico (`Roteiro`, `Direção`, `Atuação`, `Trilha Sonora / Visual`, `Ritmo / Edição`).

2. **Sumarização de Textos, Busca por Similaridade Semântica e Sistema de Perguntas e Respostas com RAG (`LCEL` + `InMemoryVectorStore`):**
   * **Sumarização Executiva Multi-Documento:** Cadeia **LCEL** (`ChatPromptTemplate | modelo | StrOutputParser`) que sintetiza e compara temas, notas e fichas técnicas de recortes do catálogo.
   * **Busca Semântica e RAG (*Retrieval-Augmented Generation*):** Conversão das fichas técnicas, sinopses e críticas do TMDB em objetos `Document`, fragmentação com `RecursiveCharacterTextSplitter`, indexação vetorial no `InMemoryVectorStore` e sistema de Perguntas e Respostas fundamentado exclusivamente nos dados recuperados da API.

3. **Agente Autônomo com Ferramentas (`@tool` + `create_agent`):**
   * Integração de ferramentas customizadas que permitem ao LLM consultar filmes em tempo real no endpoint `/search/movie` da API do TMDB e cruzar resultados com a base vetorial local.

---

## 🚀 Como Executar no Google Colab

1. Abra o arquivo [`2026_Q3_PLN_PROJETO_PRÁTICO.ipynb`](./2026_Q3_PLN_PROJETO_PR%C3%81TICO.ipynb) no **Google Colab**.
2. Configure suas chaves de acesso nos *Secrets* do Colab (`userdata`) ou informe-as via `getpass()` quando solicitado na execução:
   * `GEMINI_API_KEY`: Chave da API do Google AI Studio (Gemini).
   * `TMDB_API_KEY`: Chave da API v3 ou Read Access Token v4 do TMDB.
3. Execute as células sequencialmente.
