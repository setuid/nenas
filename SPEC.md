# Spec — App de Acompanhamento de Desenvolvimento Infantil

**Codinome do projeto:** *(a definir — sugestões: "Pequenas", "Brotinhos", "Sementinha")*
**Versão da spec:** 0.2 — incorpora Trilhas de Interesse como pilar central
**Data:** Maio 2026

---

## 1. Visão e propósito

Um app privado de família para **identificar, planejar e cultivar os interesses** de duas crianças (3–4 anos), e registrar a jornada delas ao longo do tempo. Centraliza quatro coisas hoje espalhadas entre cabeça, WhatsApp e galeria de fotos:

1. **O que aconteceu** — diário de momentos, falas, descobertas e marcos.
2. **No que ela está interessada agora** — interesses ativos identificados (cavalos, dança, Disney, dinossauros…).
3. **O que vamos fazer a respeito** — uma **trilha** concreta de experiências para cada interesse, do mais simples ao mais imersivo.
4. **Para onde estamos indo** — visão dos interesses ativos, atividades planejadas e marcos atingidos por criança.

A ideia central — e o que diferencia este app de um diário comum — é a noção de **Trilhas de Interesse**: para cada paixão identificada da criança, o app sugere e ajuda a planejar uma sequência de estímulos progressivos, com lugares reais, livros reais, cursos reais. Não é um app passivo de anotação; é um **planejador de infância intencional**.

O app é pensado para um núcleo de dois cuidadores principais (pais) e uma rede estendida de família (avós, tios, tias) que contribuem ocasionalmente.

### Princípios de design

- **Baixa fricção acima de tudo.** Registrar precisa ser tão rápido quanto mandar uma mensagem. Se demorar mais que 30 segundos para anotar algo, ninguém vai usar.
- **Privacidade primeiro.** Não é rede social. Conteúdo nunca sai do círculo familiar.
- **Mobile-first.** A maior parte dos registros vai acontecer no celular, no momento (ou logo depois) em que algo acontece.
- **Acúmulo gentil.** O valor cresce com o tempo. O app deve recompensar o histórico, não pressionar com metas.

---

## 2. Personas e níveis de acesso

### 2.1 Cuidadores principais (você e sua esposa)

- Login próprio (e-mail + senha ou magic link).
- Permissões totais: criar, editar, deletar qualquer conteúdo; gerenciar perfis das crianças; gerenciar convites da família estendida.
- Recebem notificações de novas contribuições da família estendida.

### 2.2 Família estendida (avós, tios, tias)

- Acesso por **link compartilhável + senha** (modelo "Cellar"), sem necessidade de criar conta.
- Cada link de convite é vinculado a um **nome de exibição** ("Vovó Lúcia", "Tio Pedro") definido pelos cuidadores no momento da criação do convite.
- Permissões: podem **adicionar** entradas no diário e sugerir atividades no banco de ideias; **não podem** editar/deletar conteúdo de outros, nem ver dados sensíveis (ex: notas privadas marcadas como "só pais").
- Links podem ser revogados a qualquer momento.
- Opcional (v2): controle granular — alguns familiares só leitura, outros podem contribuir.

### 2.3 As crianças

- Não usam o app. São **sujeitos** dele, não usuários.
- Cada criança tem um perfil com nome, data de nascimento, foto e tags de interesses.

---

## 3. Funcionalidades principais

### 3.1 Diário de desenvolvimento (timeline)

Feed cronológico reverso de "entradas" — qualquer registro é uma entrada.

**Campos de uma entrada:**
- Data e hora (default: agora)
- Criança(s) envolvida(s) — pode ser uma, ambas, ou "família"
- Texto livre (curto ou longo)
- Foto(s) ou vídeo(s) opcionais
- Tags (interesses, áreas de desenvolvimento — ver §3.5)
- Tipo: `momento`, `fala/citação`, `descoberta`, `marco`, `desafio`, `nota dos pais`
- Visibilidade: `família toda` (default) ou `só pais`
- Autor (preenchido automaticamente)

**Tipos especiais:**
- **Fala/citação:** campo destacado para coisas engraçadas ou marcantes que elas falam, com idade automática calculada na exibição.
- **Marco:** entrada que também aparece no painel de marcos da criança (§3.6).

**Visualizações:**
- Timeline geral (todas as crianças)
- Timeline por criança
- Filtros por tag, tipo, autor, período

### 3.2 Trilhas de Interesse (coração do app)

Quando você identifica que sua filha mais velha "adora cavalos", isso vira uma **Trilha** dedicada — um plano vivo, evolutivo, de experiências para cultivar esse interesse. Cada trilha é estruturada em **camadas de imersão crescente**:

**Camada 1 — Em casa, agora (custo zero)**
Coisas para fazer hoje, sem sair, para alimentar o interesse rapidamente.
*Ex (cavalos):* assistir "Spirit" juntos, brincar de cavalinho, desenhar cavalos, imitar sons.

**Camada 2 — Acervo (livros, mídia, brinquedos)**
Lista curada do que comprar/pegar emprestado para aprofundar.
*Ex (cavalos):* livro "O Cavalinho Azul" (Maria Clara Machado), coleção Schleich de cavalinhos, livro ilustrado sobre raças, DVDs do Cavalo Marinho.

**Camada 3 — Saídas próximas (meio dia, ônibus de distância)**
Lugares reais na cidade ou região metropolitana.
*Ex (cavalos), em São Paulo:* Jockey Club aos sábados (entrada gratuita, corridas a partir das 14h), Parque do Jockey (Vila Sônia), passear no Ibirapuera para ver os cavalos da PM.

**Camada 4 — Imersões (dia inteiro, planejado)**
Experiências mais elaboradas — viagens curtas, eventos especiais.
*Ex (cavalos):* Haras dos Nonnos em Mairiporã (passeio a cavalo, ambiente familiar), Haras Cantareira, Rancho Conquista — todos a ~1h de SP.

**Camada 5 — Compromisso contínuo**
Quando o interesse "pega" e vira parte da rotina.
*Ex (cavalos):* aulas regulares na Escola de Equitação da Sociedade Hípica Paulista (Brooklin), Donoso Equitação, ou Clube Hípico de Santo Amaro. Acompanhar evolução, marcos, primeira competição.

**Estrutura de uma Trilha:**
- Nome do interesse + criança(s) associada(s)
- Status: `recém-identificado`, `cultivando`, `pegou fogo`, `esfriou`, `arquivado`
- Data de identificação + última atividade
- Itens de cada camada (cada item = uma "atividade" individual)
- Notas livres de observação ("ela perguntou pela quinta vez essa semana")

**Estrutura de uma Atividade dentro de uma trilha:**
- Título + descrição
- Camada (1–5)
- Status: `sugestão`, `quero fazer`, `agendado` (com data), `feito`, `não foi`, `arquivado`
- Custo estimado, tempo, distância (quando aplicável)
- Para itens de lugar: endereço, link Google Maps, telefone, horário
- Para itens de acervo: link de compra (Amazon/Estante Virtual), preço, autor
- Reações depois de feito: "amou", "tolerou", "rejeitou" + nota livre
- Foto(s) opcionais, vinculadas automaticamente à entrada do diário

**Como uma trilha nasce:**
1. **Manual** — você cria a trilha "Cavalos para Marina" e o app oferece um esqueleto inicial baseado em template.
2. **Sugerida pelo app** — quando uma tag de interesse aparece em 3+ entradas do diário em 30 dias, o app sugere "Quer transformar 'cavalos' em uma Trilha?"
3. **Eventos especiais** — trilhas temporárias com prazo (ex: "Disney — dezembro 2026") com camadas adaptadas (preparação, construção de antecipação, durante a viagem, depois).

### 3.3 Geração de Trilhas com IA

Quando você cria uma trilha nova, o app pode chamar a API do Claude para gerar um **esqueleto inicial** com sugestões de cada camada, considerando:
- Idade da criança
- Cidade (já cadastrada — para sugerir lugares reais e acessíveis)
- Orçamento aproximado (livre, modesto, sem limite)
- Estação do ano (atividades ao ar livre fazem mais sentido em certas épocas)
- Outros interesses ativos (para encontrar pontes — ex: Disney + dança = filme "Encanto" + figurinos)

Você revisa, edita, descarta o que não serve e adiciona o que conhece. A IA é ponto de partida, não autoridade.

**Re-geração contextual:** "Marina já viu Spirit e leu o livro do Cavalinho Azul. Sugira mais 3 livros de cavalos para 4 anos." → resposta direta e prática.

### 3.4 Perfis das crianças

Página dedicada por criança com:
- Foto, nome, idade calculada (anos, meses)
- Interesses ativos (tags com contador de menções recentes)
- Últimos marcos
- Estatísticas leves: nº de entradas no último mês, áreas mais registradas, ideias pendentes
- Linha do tempo só dela

### 3.5 Sistema de tags / áreas de desenvolvimento

Tags pré-definidas (editáveis) agrupadas em duas dimensões:

**Áreas de desenvolvimento** (cor azul):
motor grosso · motor fino · linguagem · cognitivo · social · emocional · autonomia · criatividade

**Interesses** (cor laranja, livre):
dinossauros · música · cozinhar · pintar · números · etc. (criados conforme aparecem nas entradas)

Tags de interesse com baixa atividade nos últimos 60 dias ficam visualmente "esmaecidas" — sinal de que talvez seja hora de revisitar ou que o interesse passou.

### 3.6 Marcos

Lista curada (não checklist obrigatória) por criança. Marcos podem ser:
- **Pré-sugeridos** por faixa etária (ex: "anda de bicicleta sem rodinha", "escreve o nome", "amarra o sapato") — biblioteca leve, não exaustiva, sem tom prescritivo.
- **Customizados** pelos pais ("aprendeu a dizer 'eu te amo' em inglês").

Marcar um marco como atingido cria entrada no diário automaticamente.

### 3.7 Notificações e digest

- Push opcional quando alguém da família estendida contribui.
- Digest semanal por e-mail (sábado de manhã): resumo da semana — nº de entradas, novos interesses, ideias adicionadas, marcos atingidos. Bom também para imprimir/arquivar no fim do ano.

---

## 4. Exemplos de Trilhas (concretos)

Estes são os tipos de plano que o app deve ser capaz de **gerar e ajudar a gerenciar**. Servem como referência de UX e como "golden output" para validar a qualidade da geração via IA.

### 4.1 Trilha "Cavalos" — filha mais velha

**Identificação:** ela menciona cavalos em desenhos, brincadeiras e filmes há 6+ semanas. Status: `cultivando`.

**Camada 1 — Em casa**
- Maratona "Spirit, o Corcel Indomável" (filme + série na Netflix)
- Brincar de cavalinho no tapete da sala — montar circuito com almofadas
- Sessão de desenho de cavalos juntos
- Imitar diferentes raças/sons (galope, trote)

**Camada 2 — Acervo**
- Livro: *O Cavalinho Azul* — Maria Clara Machado
- Livro ilustrado de raças (sugerir 2–3 opções via IA, no idioma certo)
- Set Schleich: Cavalo + estábulo (~R$ 200)
- Quebra-cabeça com cavalos
- Caderno só para desenhar cavalos (presente simbólico)

**Camada 3 — Saídas próximas**
- **Jockey Club de São Paulo** (Cidade Jardim) — sábados de tarde, corridas a partir das 14h, entrada gratuita pelo Portão 1, boa visão de pista
- **Parque do Jockey** (Vila Sônia) — caminhada e piqueniques, boa para combinar
- Cavalos da PM no **Parque Ibirapuera** aos domingos de manhã
- Visita a parque com pôneis em festas de fim de semana

**Camada 4 — Imersões**
- **Haras dos Nonnos** (Mairiporã, ~1h de SP) — recepção familiar, passeio a cavalo com criança, contato com outros animais. Ideal para primeira experiência. Aberto qua–dom.
- **Haras Cantareira** (Mairiporã) — alternativa próxima
- **Rancho Conquista** (Mairiporã) — opção mais rústica

**Camada 5 — Compromisso contínuo (se "pegar fogo")**
- Aulas regulares na **Escola de Equitação Sociedade Hípica Paulista** (Brooklin) — turmas infantis, alta avaliação
- **Donoso Equitação** (Riviera Paulista) — escola pequena e cuidadosa
- **Clube Hípico de Santo Amaro** — opção tradicional
- Acompanhar evolução: primeira aula, primeiro trote, primeira competição amadora

**Marcos sugeridos:** "Primeira vez que tocou em um cavalo de verdade", "Primeira aula de equitação", "Sabe nomear 5 raças".

---

### 4.2 Trilha "Música e Dança" — filha mais nova

**Identificação:** dança espontaneamente quando toca música, pede para repetir canções, balança sozinha. Status: `cultivando`.

**Camada 1 — Em casa**
- Playlist diária de 20 minutos de "música para dançar" (variedade: samba infantil, Palavra Cantada, Disney, Beatles)
- Bagunçar móveis e fazer "pista de dança" no domingo de manhã
- Imitar estilos: balé (na ponta), samba (mexer o quadril), robô
- Gravar vídeos curtos das coreografias dela — virar tradição
- Fazer instrumentos caseiros (chocalho de grão, tambor de panela)

**Camada 2 — Acervo**
- Livro *De Onde Vem a Música?* (Coleção De Onde Vem)
- Livros da Palavra Cantada
- Mini-piano ou xilofone Fisher-Price
- Tutu / sapatilha / saia rodada — fantasias para o "ritual" da dança
- Spotify com playlist colaborativa da família para ela

**Camada 3 — Saídas próximas**
- Apresentações infantis no **SESC** (Pompeia, Vila Mariana, Pinheiros) — programação semanal de música infantil, gratuita ou baratíssima
- **Auditório Ibirapuera** — sessões "Concertos para Bebês" da OSESP
- Festival de Inverno / temporadas infantis de balé em teatros (acompanhar agenda)
- Roda de capoeira no parque (domingo de manhã)

**Camada 4 — Imersões**
- Aula experimental de **musicalização infantil** — opções pesquisadas: **Mlly Musicalização** (Pompeia, foco em primeira infância, ótimas avaliações), **CMM Vila Carrão**, **A Clave** (Vila Gea)
- Aula experimental de **balé infantil** — opções: **Studio 3** (Jardins, turma a partir de 3–4 anos com apresentação no MASP), **Milena Malzoni Dance Center** (Vila Olímpia, balé desde 3 anos)
- Workshop pontual de dança criativa nas férias

**Camada 5 — Compromisso contínuo**
- Matrícula em musicalização ou balé (1x/semana é suficiente nessa idade)
- Apresentação de fim de ano como marco
- Continuar gravando os vídeos caseiros — virar uma série anual

**Marcos sugeridos:** "Primeira apresentação", "Sabe a letra inteira de 5 músicas", "Reconhece um instrumento pelo som".

---

### 4.3 Trilha "Disney — dezembro 2026" — temporal

Diferente das anteriores, esta é uma **trilha-evento** com começo, meio e fim. O app trata trilhas temporais como um caso especial: estrutura é por **fases temporais**, não por camadas de imersão.

**Fase 1 — Construção da antecipação (3 meses antes → setembro/outubro)**
Não exagerar — o objetivo é animar, não saturar.
- Mostrar foto da Cinderela's Castle uma vez ("vamos lá!")
- Assistir um filme Disney por semana, junto, em ritual de família
- Calendário visual contando quantas "dormidinhas faltam"
- Ler um livro infantil sobre viajar de avião

**Fase 2 — Familiarização (1 mês antes → novembro)**
- Identificar as 3–4 personagens favoritas de cada filha → focar nelas nos parques
- Mostrar vídeos curtos (1 min!) de atrações específicas que ela vai gostar
- "It's a Small World" — assistir ride no YouTube como prévia
- Comprar 1 brinquedo/pelúcia da personagem favorita para virar "companheiro de viagem"
- Conversar sobre o que vai acontecer: avião, hotel, parque, fila

**Fase 3 — Preparação prática (1 semana antes)**
- Mochila dela própria com itens escolhidos por ela
- Roupas temáticas para os dias dos parques (definir junto qual fantasia em qual dia)
- Ouvir "Disney songs playlist" no carro toda semana

**Fase 4 — Durante a viagem**
- Diário de viagem dedicado dentro do app (sub-trilha de entradas)
- Foto diária com a "personagem do dia"
- Gravar a reação dela ao ver o castelo pela primeira vez
- Colecionar pins ou autógrafos como ritual concreto

**Fase 5 — Depois (janeiro 2027)**
- Álbum de fotos físico (ritual de "voltar à viagem")
- Brincar de Disney em casa com as fantasias compradas lá
- Filme da Disney = nova categoria no ritual semanal por mais alguns meses

**Marcos:** "Primeiro voo", "Conheceu personagem favorita ao vivo", "Primeira vez em Magic Kingdom".

---

## 5. Stack técnica

**Decisão: híbrido — Supabase para backend + auth simplificada para família estendida.**

### 5.1 Frontend
- **Next.js (App Router)** + **TypeScript**
- **Tailwind CSS** + **shadcn/ui** para componentes
- **React Query** para estado de servidor
- PWA (instalável no celular, funciona offline para leitura)

### 5.2 Backend
- **Supabase** (PostgreSQL + Auth + Storage + Realtime)
- Auth do Supabase para os pais (e-mail + senha, ou magic link)
- Família estendida: tabela `share_links` com `slug` único + `password_hash` (bcrypt). Acesso gera um JWT customizado de curta duração via Edge Function.
- Storage do Supabase para fotos/vídeos, com Row Level Security (RLS) garantindo que só usuários autenticados da família acessem.

### 5.3 Modelo de dados (esboço)

```
users (cuidadores principais — gerenciado pelo Supabase Auth)
families (id, name, city, country)  -- city e country usados para sugestões
family_members (user_id, family_id, role: 'parent')
share_links (id, family_id, slug, password_hash, display_name,
             permissions, created_by, expires_at, revoked_at)

children (id, family_id, name, birth_date, photo_url)

entries (id, family_id, author_id OR share_link_id, author_display_name,
         created_at, occurred_at, type, body, visibility,
         linked_activity_id, linked_milestone_id)
entry_children (entry_id, child_id)  -- many-to-many
entry_media (entry_id, url, type, order)
entry_tags (entry_id, tag_id)

trails (id, family_id, name, description, status, kind,  -- kind: 'evergreen'|'event'
        starts_at, ends_at,  -- ends_at definido para event-trails (ex: Disney)
        created_by, created_at, ai_generated)
trail_children (trail_id, child_id)  -- many-to-many: pode ser conjunta
trail_tags (trail_id, tag_id)

activities (id, trail_id, title, description, layer,  -- layer: 1-5 ou 'phase_1'..'phase_5'
            status, scheduled_for, completed_at,
            estimated_cost_cents, estimated_duration_min,
            place_id, place_name, place_address, place_url,  -- nullable, p/ saídas
            product_url, product_price_cents,  -- nullable, p/ acervo
            reaction,  -- 'loved'|'tolerated'|'rejected'|null
            notes, created_by, ai_generated)
activity_media (activity_id, url, type)

milestones (id, child_id, title, achieved_at, entry_id)

tags (id, family_id, name, kind: 'development'|'interest', color)
```

RLS em todas as tabelas: linha só visível se `family_id` bate com a família do usuário autenticado (ou do JWT do share_link).

**Observações de modelagem:**
- Marcar uma `activity` como `completed_at` cria automaticamente uma `entry` no diário com `linked_activity_id` apontando de volta — fechando o loop entre planejar e registrar.
- `place_id` referencia o ID do Google Places quando a atividade é uma saída — permite atualizar info (horário, telefone) sem armazenar dados estáticos.
- `ai_generated` em `trails` e `activities` é flag para diferenciar conteúdo curado pelos pais vs. sugerido pela IA — útil para análise futura.

### 5.4 Deploy
- Frontend: **Vercel** (free tier suficiente).
- Backend: **Supabase** (free tier ~500MB DB, 1GB storage — vai apertar com vídeos; v2 considerar plano pago ou migrar storage para Cloudflare R2/Backblaze).
- **API do Claude** (Anthropic) para geração de trilhas — usar `claude-sonnet-4-6` como padrão (mais barato e suficiente para esse tipo de geração estruturada).
- **Google Places API** para validar e enriquecer sugestões de lugares.

---

## 6. Fluxos-chave

### 6.1 Registro rápido (caso de uso #1)
1. Pai abre o PWA no celular (já logado).
2. Tela inicial = botão grande "Registrar momento" + timeline abaixo.
3. Toca, escreve duas linhas, escolhe a criança (ou ambas), opcional foto.
4. Salva. Volta à timeline. **Tempo alvo: < 20 segundos.**

### 6.2 Vovó contribui (caso de uso #2)
1. Vovó recebe via WhatsApp o link "pequenas.app/v/lucia" + senha.
2. Abre, digita senha, marca "lembrar neste dispositivo".
3. Vê a timeline, toca em "Adicionar".
4. Escreve "Hoje a Marina me contou uma história inteira sobre o sapo da lagoa."
5. Salva. Os pais recebem push.

### 6.3 Próximo passo de uma trilha (caso de uso #3)
1. Sábado de manhã, livre.
2. Pai abre o app, vai na trilha "Cavalos da Marina" → camada 3 ou 4.
3. Vê 3 sugestões agendáveis: ir ao Jockey hoje (gratuito, perto), Haras dos Nonnos no fim de semana que vem, ou comprar o livro pendente.
4. Toca em "Jockey hoje" → status muda para `agendado`, app salva a localização para usar no Maps na hora.
5. Voltam à tarde, marca "feito", reação "amou", duas linhas no prompt automático: "Ficou hipnotizada com o cavalo número 7. Pediu pra voltar."
6. Entrada criada no diário automaticamente. Vovó recebe notificação.

### 6.4 Criar uma trilha nova (caso de uso #4)
1. Filha mais nova começou a dançar quando toca música. Você toca "+" → "Nova Trilha".
2. Escolhe interesse: "Música e Dança", criança: a mais nova.
3. Toca "Gerar sugestões com IA". Em ~15s aparece um esqueleto de trilha em 5 camadas.
4. Você revisa: aprova a maioria, descarta uma sugestão de teatro distante, edita um livro recomendado, adiciona manualmente "Roda de capoeira no Parque" que você conhece.
5. Salva. Trilha vira parte do painel da criança.

---

## 7. O que **não** está no escopo (v1)

- Compartilhamento público ou redes sociais.
- Integração com calendário/agenda nativo do telefone (v2).
- Compra direta de ingressos/livros pelo app (apenas links externos).
- Gamificação ou "metas semanais" (vai contra o princípio de acúmulo gentil).
- Versão para tablet otimizada (mobile + desktop básico já cobrem).
- Múltiplas famílias por conta.
- Reservas/agendamentos automáticos em haras, escolas etc. (apenas marcar "agendado" manualmente).

---

## 8. Riscos e questões em aberto

- **Adoção da família estendida.** Link + senha é simples, mas ainda é fricção. Mitigação: deixar magic link no WhatsApp salvar credencial no dispositivo.
- **Volume de mídia.** Vídeos estouram o storage rápido. Precisa decidir: comprimir no upload? Limitar duração? Storage externo?
- **Qualidade das sugestões da IA.** Se a IA inventar lugares que não existem ou recomendar coisas inadequadas para a idade, o app perde credibilidade rápido. Precisa ter: (a) integração com Google Places para validar lugares, (b) revisão humana antes de salvar uma trilha gerada, (c) sistema de feedback ("essa sugestão não fez sentido") para melhorar prompts.
- **Custo da API do Claude.** Geração de trilhas é cara em tokens. Estimativa: ~5k tokens por trilha gerada. Cachear sugestões e permitir só X gerações/mês por família.
- **O que fazer quando elas crescerem?** O app precisa envelhecer bem — eventualmente as próprias crianças vão querer ver isso. Pensar em "abrir o arquivo" como funcionalidade futura (export para livro, álbum digital).
- **Backup e portabilidade.** Export completo em JSON + mídias deveria existir desde o dia 1. Esse conteúdo é insubstituível.
- **Gestão de senha dos links.** Se um link vaza, é fácil revogar — mas precisa ter UI clara para isso.
- **Pressão sutil de "produzir infância".** Trilhas estruturadas podem virar checklist culpabilizante. O tom da UI precisa enfatizar exploração, não execução. Sem badges, sem porcentagens de "completude" de uma trilha.

---

## 9. Roadmap sugerido

**MVP (5–7 semanas):**
- Auth dos pais
- Perfis das crianças
- Diário com texto + foto + tags
- Timeline básica
- **Trilhas de Interesse** (estrutura manual, sem IA — você cria camadas e atividades à mão)
- Convites por link + senha (só leitura + adicionar entrada)

**v1.0 (+4 semanas):**
- **Geração de trilhas via API do Claude** (esqueleto inicial baseado em interesse + idade + cidade)
- Integração com Google Places para validar/enriquecer lugares sugeridos
- Trilhas-evento (com prazo, como Disney)
- Marcos
- Digest semanal por e-mail
- Export JSON

**v1.5:**
- PWA offline-first
- Vídeos com compressão
- Sugestões da família estendida com aprovação dos pais (opcional)
- Recomendação automática de criar trilha quando uma tag aparece em 3+ entradas

**v2 (futuro):**
- IA propõe próxima atividade dentro de uma trilha já em andamento (ex: "vocês foram ao Jockey, que tal o Haras dos Nonnos no próximo fim de semana?")
- "Livro do ano" — export bonito em PDF dos melhores momentos
- Integração com calendário do telefone para atividades agendadas
- App nativo se PWA limitar muito
