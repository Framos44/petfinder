<div align="center">

# 🐾 PetMatch AI

**Reencontrando animais perdidos com visão computacional.**

Envie a foto de um animal e o PetMatch AI mostra os registros de animais perdidos e encontrados
que são **visualmente mais parecidos**, usando o modelo de IA **CLIP**.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-CLIP-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)

</div>

---

## 📌 Sobre

Quando um animal se perde, tutores, quem encontrou o bicho na rua e ONGs costumam publicar fotos em lugares diferentes, e cruzar essas informações é difícil. O **PetMatch AI** reúne os registros em um só lugar e usa IA para comparar as fotos:

- **Tutores** cadastram o animal que perderam.
- **Quem encontrou** um animal cadastra a foto e o local.
- **Qualquer pessoa** pode enviar uma foto e ver os registros mais parecidos.

> ⚠️ A similaridade visual indica apenas **possíveis correspondências**. Ela não confirma que é o mesmo animal. A confirmação final sempre é feita por uma pessoa, conferindo sinais particulares, local e data.

## ✨ Funcionalidades

| Página | O que faz |
|---|---|
| 🏠 **Início** | Explica o fluxo e mostra quantos registros existem (total, perdidos e encontrados) |
| ➕ **Cadastrar** | Registra um animal **perdido** ou **encontrado** com foto, espécie, cor e características, data, cidade e coordenadas opcionais |
| 🔍 **Buscar por foto** | Compara uma foto com todos os registros e lista os mais parecidos, com filtros por espécie e tipo e escolha de quantos resultados (1 a 20) |
| 📋 **Registros** | Mostra todos os cadastros em grade, com filtro por tipo |

Outros recursos:
- 🗺️ **Link para o OpenStreetMap** quando o registro tem coordenadas.
- 🧪 **Modo demonstração local:** sem Supabase configurado, os registros ficam em um arquivo JSON na própria máquina, e a interface avisa isso.
- 🔒 **Validação de imagens:** confere extensão, tamanho, conteúdo real e resolução, e **remove os dados EXIF** (que podem conter a localização de quem tirou a foto).
- 🙈 **Privacidade:** a foto usada na busca **não é salva**, e o formulário pede para não incluir telefone ou endereço.

## 🧠 Como a busca funciona

```text
 Foto enviada ──▶ CLIP ──▶ embedding (vetor)
                                 │
                                 ▼  similaridade de cosseno
 Fotos cadastradas ──▶ CLIP ──▶ embeddings (em cache na memória)
                                 │
                                 ▼
               Ranking: do mais ao menos parecido ──▶ fotos + detalhes
```

1. O modelo pré-treinado [`openai/clip-vit-base-patch32`](https://huggingface.co/openai/clip-vit-base-patch32) transforma cada imagem em um vetor (*embedding*).
2. O vetor da foto enviada é comparado com o de cada registro por **similaridade de cosseno**.
3. Os resultados são ordenados do mais ao menos parecido e exibidos com foto, nota de semelhança e detalhes.

O modelo é carregado **uma única vez** (`st.cache_resource`), e os embeddings das fotos cadastradas ficam em cache na memória, então só a primeira busca é mais lenta.

**Resultado nos testes:** com as imagens de demonstração, a foto correta ficou em **1º lugar em 6 de 6 buscas**, com nota de semelhança entre 0,947 e 0,980.

## 🚀 Como rodar

Pré-requisito: **Python 3.12**.

```bash
# 1. Crie e ative um ambiente virtual
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux / macOS

# 2. Instale as dependências
pip install -r requirements.txt

# 3. Configure o ambiente (opcional)
copy .env.example .env           # Windows  (cp no Linux/macOS)

# 4. Inicie o app
streamlit run app.py
```

O CLIP (cerca de 600 MB) é baixado do Hugging Face no primeiro uso.

### Supabase ou modo local

| Variável | Para que serve |
|---|---|
| `SUPABASE_URL` / `SUPABASE_KEY` | Conexão com o Supabase. **Deixe em branco para usar o modo demonstração local.** |
| `SUPABASE_TABLE` | Nome da tabela (padrão: `animal_reports`) |
| `IMAGES_DIR` | Pasta onde as fotos são salvas (padrão: `data/images`) |
| `DEMO_DB_PATH` | Arquivo JSON do modo local (padrão: `data/demo_db.json`) |
| `CLIP_MODEL_NAME` | Modelo CLIP usado (padrão: `openai/clip-vit-base-patch32`) |
| `MAX_UPLOAD_MB` | Tamanho máximo da imagem enviada (padrão: 5 MB) |

Para usar o Supabase, crie a tabela com o script `sql/schema.sql`, que já inclui as regras de segurança (RLS).

### Dados de demonstração

```bash
python scripts/seed_demo.py                          # gera registros com imagens sintéticas
python scripts/seed_demo.py --from-folder fotos/     # usa fotos suas (autorizadas)
python scripts/check_search.py                       # mede a precisão da busca
```

### Testes

```bash
pytest
```

São 32 testes: banco de dados, validação de imagens, busca (com um modelo falso) e interface (com o Streamlit AppTest).

## 🗂️ Estrutura

```text
├── app.py               # Interface Streamlit (4 páginas)
├── src/
│   ├── config.py        # Leitura das variáveis de ambiente
│   ├── database.py      # Supabase ou repositório local + validação dos registros
│   ├── image_service.py # Validação, limpeza de EXIF e armazenamento das fotos
│   └── matching.py      # CLIP, cache de embeddings e ranking por similaridade
├── scripts/             # seed_demo.py e check_search.py
├── sql/schema.sql       # Tabela animal_reports + RLS
├── tests/               # Testes com pytest
├── data/images/         # Fotos (não versionadas)
├── requirements.txt
└── .env.example
```

O planejamento do projeto está em [`requirements.md`](requirements.md) (requisitos), [`design.md`](design.md) (arquitetura) e [`task.md`](task.md) (tarefas).

## 📈 Status e limitações

- [x] Cadastro, listagem e busca visual funcionando no modo local
- [x] Validação de imagens e proteção de credenciais
- [x] 32 testes automatizados passando
- [ ] Testar com o Supabase real (o script `sql/schema.sql` está pronto)
- [ ] Testar com fotos reais autorizadas (até agora só com imagens sintéticas)

**Limitações conhecidas:**
- O CLIP encontra semelhança **visual**, então dois animais parecidos podem ter nota alta.
- As fotos ficam no disco local e não aparecem se o app rodar em outra máquina.

## 👥 Equipe

Projeto desenvolvido pelo **Grupo 15**:

- **Felipe Ramos**: [GitHub](https://github.com/Framos44) · [LinkedIn](https://www.linkedin.com/in/felipe-domingos-ramos-2745692a8)
- **Vinicius Barboza**
- **Davi Marins**
