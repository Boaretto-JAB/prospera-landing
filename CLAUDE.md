# CLAUDE.md — Memória do projeto Prospera Landing

> Este arquivo serve de **memória** para as próximas sessões de trabalho neste
> repositório. Leia-o no início de cada sessão. O dono do projeto é **iniciante
> em programação** e se comunica em **português (PT-BR)** — explique tudo de
> forma simples e trabalhe com calma.
>
> 📌 **Regra permanente para os agentes:** a cada mudança no código ou no conteúdo,
> **atualize este CLAUDE.md e o README.md no mesmo commit (ou no commit seguinte)**,
> para que eles sempre reflitam o estado atual do site. Faça commits pequenos e
> frequentes. Este é um projeto pessoal do dono: pode dar push direto na `main`
> (exceto posts do blog, que vão por PR — ver seção 7).

> 🆕 **23/10/2026 — grande atualização (comparação com o site da Contplan):**
> nome padronizado **"Prospera Consultoria Contábil"** (igual ao CNPJ); rodapé com
> CNPJ e CRC das responsáveis técnicas; botão **Área do cliente** → Portal do Cliente
> do Onvio (`https://onvio.com.br`); prévia de link no WhatsApp/redes (`og:image`) +
> dados estruturados para o Google + `robots.txt`/`sitemap.xml`; contador de visitas
> **GoatCounter** (sem cookies); home com **faixa de destaques**, seção **Tecnologia**,
> formulário **"Peça uma proposta"** (abre o WhatsApp); calculadora com botão
> **"Enviar esta simulação"** e a regra dos **lucros acima de R$ 50 mil/mês**;
> **4 páginas "Contabilidade para…"**; **gerador do site** (`_scripts/build.mjs`) e
> **blog** com post semanal automático em **rascunho + aprovação** (PR).
> Correção: o topo da home ficava em branco para quem usa "reduzir movimento".

---

## 1. O que é este projeto

Site institucional da **Prospera Consultoria Contábil** (razão social: Prospera
Consultoria Contábil Ltda, CNPJ 58.525.311/0001-54), escritório de contabilidade de
**Capinzal/SC** para empresas de **serviço, comércio e indústria**, no Simples Nacional, no Lucro Presumido e no
Lucro Real. *(Até 14/11/2026 o foco era só prestadores de serviço no Simples; o João ampliou nesse dia. A
Calculadora e o Guia do CNPJ continuam sendo do Simples/prestadores, porque é o conteúdo deles.)*

- **Repositório:** `Boaretto-JAB/prospera-landing` (GitHub, público)
- **Hospedagem:** GitHub Pages (publicação automática a cada `git push` na `main`, ~1 min)
- **Domínio:** https://prospera-contabil.com (arquivo `CNAME`)
- O GitHub Pages roda o Jekyll por padrão: arquivos/pastas que começam com `_` **não**
  são publicados, e o `_config.yml` tira `CLAUDE.md` e `README.md` do site.
- **Não há build no servidor.** As páginas geradas (ramos e blog) são produzidas
  **localmente** por `node _scripts/build.mjs` e commitadas junto com o `.md`.

---

## 2. Arquivos do repositório

| Arquivo / pasta | O que é | Edita como? |
|---|---|---|
| `index.html` | Home (landing). | À mão — **exceto** os trechos entre marcadores `<!-- BLOG:… -->` / `<!-- RAMOS:… -->`, que o build reescreve. |
| `calculadora.html` | Calculadora do Simples Nacional. | À mão. |
| `guia-cnpj.html` | Guia do CNPJ (7 temas educativos). | À mão. |
| `contabilidade-para-*.html` | 4 páginas de ramo. | **Geradas** — edite `_conteudo/ramos/*.md` e rode o build. |
| `blog/` | Lista do blog, posts e `feed.xml`. | **Gerados** — edite `_conteudo/blog/*.md` e rode o build. |
| `sitemap.xml` | Mapa do site para o Google. | **Gerado** pelo build. |
| `robots.txt` | Libera o site para buscadores e aponta o sitemap. | À mão (raramente). |
| `assets/` | `logo.png`, `favicon.png` (extraídos do base64, mesmos bytes), `og-image.jpg` (1200×630, prévia de link), `pagina.css`/`pagina.js` (páginas geradas), `contador.js` (cliques). | À mão. |
| `_conteudo/ramos/` | Textos das páginas "Contabilidade para…" (Markdown + cabeçalho). | À mão. |
| `_conteudo/paginas/` | Páginas avulsas (`<endereco>.md` → `/<endereco>.html`). Hoje: `nossa-tecnologia.md`, `equipe.md` e `politica-de-privacidade.md` (16/11/2026). | À mão + rodar build. |
| `politica-de-privacidade.html` | Política de privacidade (LGPD). Link **"Política de privacidade"** no rodapé de todas as páginas (coluna Navegação na home e nas geradas; linha de links na calculadora e no Guia). Ver seção 8c. | **Gerada** — edite `_conteudo/paginas/politica-de-privacidade.md`. |
| `nossa-tecnologia.html` | Página "Nossa tecnologia". | **Gerada** — edite `_conteudo/paginas/nossa-tecnologia.md`. |
| `equipe.html` | Página "Nossa equipe" (os 3 sócios, CRCs das contadoras), **sem fotos por enquanto** (decisão do João, 16/11/2026: as fotos entram depois). | **Gerada** — edite `_conteudo/paginas/equipe.md`. |
| `contabilidade-meio-oeste-sc.html` | Página "Atendemos o Meio-Oeste" (16/11/2026): UMA página para as 12 cidades escolhidas pelo João (Capinzal, Ouro, Zortéa, Piratuba, Ipira, Joaçaba, Herval d'Oeste, Luzerna, Erval Velho, Ibicaré, Treze Tílias, Campos Novos). Nunca uma página por cidade ("doorway", o Google rebaixa). Sem ISS por cidade sem conferir na prefeitura. | **Gerada** — edite `_conteudo/paginas/contabilidade-meio-oeste-sc.md`. |
| `_conteudo/blog/` | Posts do blog (`AAAA-MM-DD-endereco.md`). | À mão / tarefa semanal. |
| `_conteudo/GUIA-EDITORIAL-BLOG.md` | Regras de escrita e exatidão do blog, formato e pauta. | À mão. |
| `_conteudo/rascunhos/pacotes.md` | Rascunho dos pacotes (decisões pendentes das sócias). | À mão. |
| `_modelos/pagina.html` | Modelo (topo, menu, rodapé) das páginas geradas. | À mão + rodar build. |
| `_scripts/build.mjs` | Gerador. `_scripts/vendor/marked.esm.js` = conversor de Markdown (marked 15.0.12, MIT). | À mão. |
| `_config.yml` | Exclusões do Jekyll/GitHub Pages. | Cuidado: YAML inválido derruba a publicação. |
| `CNAME`, `CLAUDE.md`, `README.md` | Domínio e documentação. | À mão. |

### ⚠️ Linhas de base64 (NÃO editar)
O logo e o favicon das 3 páginas feitas à mão estão embutidos como base64 em
**linhas únicas muito longas**. **Nunca recrie nem recodifique esse base64.**
Posições atuais (deslizam quando o arquivo muda — confirme com
`awk '{ if (length($0) > 5000) print NR }' arquivo.html`):

- `index.html`: linha **10** (favicon), **467** e **530** (logo) — 1074 linhas no total (16/11/2026)
- `calculadora.html`: linha **19** (favicon), **150** (logo) — 456 linhas (16/11/2026)
- `guia-cnpj.html`: linha **19** (favicon), **125** (logo) — 255 linhas (05/11/2026)

As páginas **geradas** usam `/assets/logo.png` e `/assets/favicon.png` (mesma imagem).

---

## 3. Identidade visual (manter sempre)

Estilo **clássico e elegante**; tema claro (marfim) com painéis azul-marinho.

- **Fontes (Google Fonts):** `Cinzel` (marca/rótulos), `Cormorant Garamond` (títulos),
  `EB Garamond` (corpo).
- **Cores:** navy `#12436C`, navy-deep `#0E3556`, navy-soft `#1C5586`, ink `#16181D`,
  paper/marfim `#F7F4EE`, branco `#FFFFFF`, linha `rgba(22,24,29,.13)`, WhatsApp `#25D366`.
- **Ícone do WhatsApp:** use o caminho SVG **longo** (logo completo, ~894 caracteres, igual
  ao do botão do topo da home). O caminho curto (~695) vira uma bolha cheia.
- Sempre **responsivo**, **acessível** e com animações que respeitam
  `prefers-reduced-motion` (na home, `.hero .anim` precisa de `opacity:1` nesse modo —
  sem isso o topo some).

---

## 4. Estrutura da `index.html`

- **Header fixo**: logo + menu (Sobre, Serviços, Calculadora, Guia do CNPJ, [Blog],
  Dúvidas, Contato) + botão **Área do cliente** (Onvio). Menu vira hambúrguer em ≤1100px;
  o botão Área do cliente some em ≤760px (fica no menu do celular).
  ⚠️ O menu do topo da home está **no limite**: com um 8º item ("Pacotes", testado em 16/11/2026) ele encosta
  no logo (4–9 px de folga em qualquer largura, porque o `.wrap` tem largura máxima). Por isso "Pacotes" fica
  só no menu do celular e no rodapé da home. Nas páginas geradas (sem "Dúvidas") o topo tem "Pacotes" e sobra espaço.
- **Hero**: headline + botões "Falar no WhatsApp" e "Peça uma proposta" (`#proposta`).
- **Faixa de destaques**: 15+ anos de experiência de cada sócio · 4 estados com clientes ·
  100% digital. (Os sócios **não** querem mostrar o número de empresas por enquanto.)
- **01 Sobre** + 3 pilares. Desde 14/11/2026 (pedido do João) o texto fala nos **três sócios**, cada um com mais de
  15 anos de experiência. Desde 16/11/2026 (decisão do João) as áreas são divididas como na apresentação comercial:
  Solange C. F. Boaretto nas áreas contábil e fiscal, Taynara M. Bugança no departamento pessoal (as duas são as
  **responsáveis técnicas**, CRC no rodapé) e o engenheiro de produção mecânica João Augusto Boaretto na gestão
  financeira (dos clientes e do escritório) e na tecnologia. Formação de cada um: página `equipe.html`.
- **02 Serviços**: 6 cards + `<!-- RAMOS:SERVICOS -->` (links das páginas de ramo).
- **03 Tecnologia a seu favor** (`#tecnologia`): Caixa Postal/DCTFWeb, certidões,
  certificado/procuração, emissor NFS-e, conferência com IA, Portal do Cliente.
  Só afirme o que de fato roda nos sistemas da Prospera. No fim da seção, link para a página
  **Nossa tecnologia** (`/nossa-tecnologia.html`, desde 16/11/2026), que detalha cada item e também
  fala da Junta Comercial. O rodapé ("Navegação") da home e das páginas geradas também tem o link.
- **Pacotes** (`#pacotes`, publicado com o OK do João): Essencial, Gestão e Estratégico, **sem preço e sem
  limites** (decisões de 16/11/2026). Embaixo, a linha "Contratados à parte" (pedido do João, 16/11/2026). A fonte
  oficial dos pacotes é o repo **privado** `agencia-prospera` (`marca/pacotes.md`); limites e valores nunca aqui. Os 3 cartões ficam
  sempre em 3 colunas até 760px (regra `#pacotes .services`), e o nome do pacote vem acima do título.
- **Depoimentos**: bloco pronto, **comentado (fora do ar)**. Para publicar, ver as instruções dentro do comentário.
- O texto do **Sobre** termina com o link "Conheça a equipe" (`/equipe.html`); o rodapé também tem "Nossa equipe".
- `<!-- BLOG:NOVIDADES -->`: 3 posts mais recentes (só aparece quando há posts).
- **04 Dúvidas** (FAQ em acordeão) + link para o Guia.
- **05 Proposta** (`#proposta`): formulário (nome, situação, ramo, faturamento, funcionários,
  cidade, observação) que **monta a mensagem e abre o WhatsApp** — nada é guardado.
  `/?ramo=Saúde#proposta` já escolhe o ramo (usado pelas páginas de ramo).
- **Contato** (painel marinho) + **Footer** (4 colunas: marca, navegação, "Para quem
  atendemos" via `<!-- RAMOS:RODAPE -->`, contato) + linha legal com CNPJ e CRC.
- **JavaScript no fim**: ano, header ao rolar, menu mobile, FAQ, formulário de proposta,
  animações.

### Dados de contato e legais (manter consistentes em todas as páginas)
- **WhatsApp:** (49) 99840-0684 → `https://wa.me/5549998400684`
- **E-mail:** contato@prospera-contabil.com · **Instagram:** @prospera.contabil
- **Localidade:** **Capinzal/SC · atendimento 100% digital.** A rua e o número **não aparecem** no site
  (decisão do dono em 05/11/2026: o endereço não recebe clientes; o Perfil do Google é de "área de atendimento").
  Nos dados estruturados da home, o `PostalAddress` tem só cidade, UF, CEP e país.
- **Horário:** segunda a sexta, das 8h às 18h
- **Razão social / CNPJ:** Prospera Consultoria Contábil Ltda · 58.525.311/0001-54
- **Responsáveis técnicas:** Solange C. F. Boaretto — CRC/SC 040604/O-4 ·
  Taynara M. Bugança — CRC/SC 047426/O (a empresa não tem nº próprio informado)
- **Área do cliente:** Portal do Cliente do Onvio → `https://onvio.com.br`

---

## 5. Calculadora (`calculadora.html`) — regras fiscais

Calcula o **DAS**, o **pró-labore líquido** e quanto **sobra para o sócio**, em tempo real.
Valores **vigentes em 2026**. Campos abrem em branco (vazio = zero); Anexo começa em III.
Três botões: **Anexo III**, **Anexo IV** (advocacia, desde 16/11/2026) e **Anexo V**.
`calculadora.html?anexo=IV` (ou `III`/`V`) já abre no anexo escolhido — a página de advocacia usa esse link.

**Fórmulas (não quebrar):**
- **DAS** = faturamento × alíquota efetiva; **efetiva** = (RBT12 × nominal − dedução) ÷ RBT12;
  **RBT12** = faturamento × 12. Tabelas `ANEXO_III`/`ANEXO_IV`/`ANEXO_V` no JS.
- **Fator R** = (pró-labore + folha + encargos) ÷ faturamento. No Anexo V, Fator R ≥ 28% →
  tributa pelo Anexo III. No Anexo IV **não se aplica** (a advocacia fica sempre nele).
- **Anexo IV (advocacia — LC 123, art. 18, § 5º-C, VII):** tabela 4,5% / 9% (−8.100) / 10,2% (−12.420) /
  14% (−39.780) / 22% (−183.780) / 33% (−828.000) (LC 155/2016). O **INSS patronal (CPP) fica fora do DAS**
  e aparece no quadro "INSS patronal (fora do DAS)": **20% sobre o pró-labore** (sem teto) + **(20% + RAT 1%)
  sobre a folha** (salário + 1/12 de 13º + 1/12 de férias com 1/3) — `CPP_PATRONAL`, `RAT_ADVOCACIA`, `cppFolha()`.
  RAT 1% = risco leve do CNAE 6911-7/01 (Decreto 3.048, Anexo V), sem o FAP (multiplicador 0,5 a 2,0 de cada
  empresa). Sem "terceiros"/Sistema S (LC 123, art. 13, § 3º). Lucro = faturamento − DAS − CPP − pró-labore −
  folha − despesas.
- **INSS pró-labore:** 11%, teto R$ 8.475,55. **IRPF (Lei 15.270/2025):** isento até
  R$ 5.000; redutor `978,62 − 0,133145 × rendimento` até R$ 7.350; acima, tabela cheia.
- **Encargos da folha ≈ 29%.**
- **Lucros (Lei 15.270/2025):** isentos até **R$ 50 mil/mês** por sócio; acima disso,
  **retenção de 10% sobre o total** (`LIMITE_LUCRO_ISENTO`, `ALIQ_IRRF_LUCRO`) — posição da
  Receita, tema em discussão judicial; aparece um aviso. Considera um único sócio.
- **Botão "Enviar esta simulação"** (`#waSimulacao`): monta a mensagem do WhatsApp com os
  números da tela (função `atualizarWhatsApp`).

**Conferência (revalidar depois de mexer no JS):**
- R$ 27.000, Anexo III, pró-labore R$ 1.621, folha 0, despesas R$ 350 → **DAS R$ 2.244,00**
  (8,3111%) e **líquido R$ 24.227,69** (sem despesas: R$ 24.577,69).
- R$ 100.000, Anexo III, pró-labore R$ 1.621 → lucro R$ 85.349,00, **retenção R$ 8.534,90**,
  **líquido R$ 78.256,79**.
- R$ 30.000, Anexo IV, pró-labore R$ 1.621 → **DAS R$ 2.025,00** (6,75%, igual à apresentação comercial do
  portal), **INSS patronal R$ 324,20** e **líquido R$ 27.472,49**.
- R$ 30.000, Anexo IV, pró-labore R$ 1.621, folha R$ 3.000, despesas R$ 500 → **INSS patronal R$ 1.076,70**
  (324,20 + 752,50) e **líquido R$ 22.349,99**.

> ⚠️ Esses números mudam por ano e por lei. **Antes de alterar qualquer valor fiscal**,
> pesquise a regra vigente e **informe a fonte** ao dono. Mantenha o aviso de
> "estimativa, não substitui a apuração oficial".

---

## 6. Páginas geradas e o build

```bash
node _scripts/build.mjs      # na raiz do repositório (Node 18+; sem npm install)
```

- Lê `_conteudo/ramos/*.md` e `_conteudo/blog/AAAA-MM-DD-*.md`, aplica `_modelos/pagina.html`
  e grava: `contabilidade-para-*.html`, `blog/` (posts, lista e `feed.xml`), `sitemap.xml` e
  os trechos marcados do `index.html` (`BLOG:NAV`, `BLOG:NOVIDADES`, `RAMOS:SERVICOS`,
  `RAMOS:RODAPE`). Apaga páginas geradas cujo `.md` sumiu.
- **Valida** os `.md` (campos obrigatórios, data, categoria, resumo ≤ 170 caracteres,
  seção `## Fontes` nos posts) e **não grava nada** se houver erro (mostra ❌ e a lista).
- O link **"Blog"** no menu e a seção **Novidades** só aparecem quando existe pelo menos 1 post.
- Cabeçalho das páginas de ramo: `titulo`, `titulo_seo`, `resumo`, `menu`, `ordem`,
  `eyebrow`, `mensagem_whatsapp`, `ramo_formulario` (tem que ser igual a uma opção do
  campo "Ramo" do formulário da home).
- **Páginas avulsas** (desde 16/11/2026): `_conteudo/paginas/<endereco>.md` vira `/<endereco>.html` com o mesmo
  modelo. Cabeçalho: `titulo`, `titulo_seo` (≤ 60), `resumo` (≤ 160), `eyebrow`, `mensagem_whatsapp`. Entram no
  sitemap. O HTML gerado leva a marca `<!-- pagina-gerada: … -->`: é por ela que o build apaga a página quando o
  `.md` some (páginas feitas à mão nunca têm a marca). Endereços de outras páginas (`index`, `calculadora`,
  `guia-cnpj`, `contabilidade-para-…`) são recusados.
- Páginas de ramo atuais: Profissional PJ (exemplo do Fator R: R$ 15 mil/mês → +R$ 1.141,31),
  Saúde, Engenharia e arquitetura, TI/marketing/consultoria e **Advocacia** (14/11/2026, `ordem: 5`).
  O campo "Ramo" do formulário também tem Comércio e Indústria (ainda sem página).

---

## 7. Blog (rascunho + aprovação)

- **Regras de escrita:** `_conteudo/GUIA-EDITORIAL-BLOG.md` (fontes oficiais obrigatórias,
  categorias, formato, pauta). Nunca citar clientes nem dados internos.
- **Posts NUNCA vão direto para a `main`.** Ficam numa branch `blog/…` com um **Pull Request
  "Blog: …"**; o João (dono) lê e clica em **Merge** para publicar (~1 min).
  Cuidado com `git add -A` em outra branch enquanto há posts não commitados na pasta — foi
  assim que, em 23/10, 3 posts escaparam para a `main` por alguns minutos.
- **Aprovar também pelo portal (desde 16/11/2026):** a Agência do portal
  (`agencia.prospera-contabil.com` → Conteúdo → Fila, monorepo `prospera-suite`, `apps/agencia/src/lib/blog.ts`)
  lista os PRs "Blog: …" abertos **da própria branch deste repositório** (PR de fork é ignorado), mostra a
  prévia da página gerada e deixa o mestre fazer o **Merge** ("Aprovar e publicar no site"), comentar um
  **pedido de ajuste** (comentário que começa com `**Pedido de ajuste (portal da Agência):**`) ou **fechar** o
  PR (Descartar). Usa um token fine-grained só deste repositório (`GITHUB_BLOG_TOKEN` na Vercel). O GitHub
  continua valendo do mesmo jeito. Por isso: mantenha o padrão `_conteudo/blog/AAAA-MM-DD-endereco.md` +
  `blog/<endereco>.html` gerado no mesmo PR (a prévia do portal é essa página) e não coloque nada que não seja
  do blog num PR "Blog: …" (o portal avisa, mas publica o PR inteiro).
  **1ª aprovação pelo portal: PR #10 em 16/11/2026** (troca da fonte da Lei 15.270 nos posts do Fator R e dos lucros
  acima de R$ 50 mil): Merge `03d835c` às 07h35 com o comentário "✅ Aprovado no portal da Agência…", conferido no ar.
- **Conflito ao aprovar ("O GitHub não deixou publicar")**: acontece quando outra mudança entrou na `main` depois que o
  ramo do PR foi criado e as duas mexem nas mesmas páginas geradas (lista do blog, Novidades, feed). Conserto: juntar a
  `main` no ramo (`git merge origin/main`), nos conflitos de `.html` gerado ficar com a versão da `main` e rodar o build
  de novo (ele refaz tudo a partir dos `.md`), commit e push no ramo. Nunca resolver à mão o HTML gerado. Caso real em
  16/11/2026 (PR #13, depois do post do dia): o post de hoje também estava gerado com o modelo antigo (sem "Pacotes",
  "Nossa equipe" e "Política de privacidade" no menu) e a nova geração corrigiu.
- **Tarefa agendada semanal** "Blog semanal da Prospera" (id `trig_01K3GpzZqcZoDNr4oyApcu5G`):
  toda **segunda às 7h38 (Brasília)** abre uma sessão nova que pesquisa as novidades, escreve
  1 post, roda o build e abre (ou acrescenta ao) PR pendente. Avisa o dono por push/e-mail.
- **Blog no ar desde 23/10/2026** (PR #1 aprovado pelo dono e mesclado): 3 posts — NFS-e
  Nacional em 1º/11/2026, lucros acima de R$ 50 mil, Fator R. O link "Blog" e a seção
  "Novidades" da home já aparecem.
- **26/10/2026 — 4º post publicado** "IBS e CBS no Simples Nacional: prazo para escolher termina em 30/10"
  (Reforma Tributária): escrito à mão, PR #2 aprovado pelo dono (Merge 26/10, `3fe8b82`); conferido no ar
  (post, lista do blog, Novidades da home e sitemap). Tem data de validade: depois de 30/10/2026, pensar em
  atualizar (`atualizado:`) para a janela de março/2027 ou tirar do destaque.
- **01/12/2026 — post de 16/11 (fim do regime de caixa) atualizado** (`atualizado: 2026-12-01`): a seção sobre as notas de
  2026 não pagas agora traz a regra da Resolução CGSN 196/2026 (art. 144-C: o que falta receber em 31/12/2026 entra na
  apuração de dezembro/2026, DAS de 20/01/2027, sem nova tributação no recebimento), com link para o post de 30/11 e a
  notícia da Receita de 24/11/2026 nas Fontes. Vai por PR "Blog: atualização…".
- ✅ **26/10/2026 — rotina consertada** (com o OK do João): `Boaretto-JAB/prospera-landing` incluído nas
  **fontes** da rotina (por isso ela agora consegue dar push), texto sem o passo `add_repo`, "o João aprova"
  e, se o push/PR falhar, o resumo começa com **"FALHOU:"**. Validada com "Rodar agora".
- ⚠️ **26/10/2026 — a tarefa semanal falhou em silêncio (antes do conserto):** escreveu o post, mas o push deu
  **403** porque este repo não está nas **fontes (repositórios)** da rotina, e a execução saiu
  como "succeeded" mesmo assim. Conserto: adicionar `Boaretto-JAB/prospera-landing` (com
  escrita) nas fontes da rotina em claude.ai/code. Para validar, use "Rodar agora" e confira se
  a branch `blog/…` e o PR aparecem no GitHub (o status sozinho não prova nada).

---

## 8. Contador de visitas (GoatCounter)

- Script em todas as páginas: `https://prospera-contabil.goatcounter.com/count` (grátis, sem
  cookies → não precisa de aviso de cookies). `assets/contador.js` registra cliques no
  WhatsApp (`whatsapp`) e na Área do cliente (`area-do-cliente`); o formulário registra
  `proposta-enviada`.
- ✅ Conta criada pelo João em 27/10/2026 com o código **`prospera-contabil`** (com hífen); o site
  apontava para `prosperacontabil` e foi corrigido no mesmo dia. Se um dia trocar o código, mude nas 3
  páginas feitas à mão, no `_modelos/pagina.html`, no `assets/contador.js` e aqui, e rode o build.

---

## 8a. SEO básico (26/10/2026)

- **Títulos até ~60 caracteres** e **descrições entre 70 e 160** (o Google corta acima disso). Páginas fixas e de
  ramo estão dentro; os 4 primeiros posts têm 67–69 (o título do post é o próprio título do artigo) e o guia
  editorial pede ≤ 60 dali em diante. Nos posts, a aba mostra só o título do post (sem " · Blog da Prospera").
- Calculadora e Guia do CNPJ ganharam dados estruturados (WebPage + AccountingService), no fim do `<head>`.
- **Localidade igual em todo lugar (NAP):** decidido em 05/11/2026 que o endereço não recebe clientes. O Perfil
  do Google é de "área de atendimento" (sem endereço público) e o site segue igual: só "Capinzal/SC", que já está
  no rodapé de todas as páginas. A auditoria do `agencia-prospera` confere "Capinzal/SC" em cada página.
- Auditoria repetível: `scripts/auditoria_site.py` no repo privado `Boaretto-JAB/agencia-prospera`.

- **16/11/2026 (Etapa 3 da Agência):** descrição da home encurtada (146 caracteres), título e resumo da página de
  advocacia dentro do limite, e **cidades atendidas** no `areaServed` dos dados estruturados da home (Capinzal,
  Joaçaba, Campos Novos, Santa Catarina e Brasil — a presença local decidida em 26/10/2026; **ampliado no mesmo dia para as
  12 cidades da página do Meio-Oeste**), já que a Prospera não
  tem Perfil da Empresa no Google. Posts: campo opcional **`titulo_seo`** (até 60) no cabeçalho, usado na aba e no
  Google quando o título do artigo passa de 60; o título do artigo continua o mesmo.

## 8b. Google Search Console

- Propriedade **prefixo de URL** `https://prospera-contabil.com`, verificada pela **tag HTML**
  `google-site-verification` no `<head>` do `index.html` (25/10/2026, conta
  contato@prospera-contabil.com). **Não apague essa tag** — sem ela o Google desverifica o site.
- 25/10/2026: sitemap enviado e indexação da home e do `/blog/` solicitada.

## 8c. Política de privacidade (16/11/2026)

- Página `politica-de-privacidade.html`, pedida para o **LinkedIn**: o pedido de acesso à API (publicação automática
  na página da empresa pelo painel da Agência) exige o link de uma política de privacidade. A Meta (Instagram) também
  aceita o mesmo link.
- **Só afirma o que é verdade hoje:** sem cookies, GoatCounter (não guarda IP), Google Fonts (o Google recebe o IP),
  GitHub Pages (registra IP por segurança), formulário e calculadora que só abrem o WhatsApp, e a publicação
  automática que guarda a autorização cifrada e não coleta dados de seguidores. **Mudou o site ou um sistema
  (cookie, formulário que grava, novo contador, anúncios)? Revise a página e a data "Última atualização".**
- Artigos da LGPD citados (7º II/V/VI, 11 II "a", 16 I, 18, 19 II, 39, 41, 48) conferidos no Planalto em 16/11/2026.
- Encarregado (LGPD, art. 41) indicado na página: **João Augusto Boaretto**, pelo contato@prospera-contabil.com
  (confirmado pelo João ao aprovar).
- **No ar desde 16/11/2026:** PR #12, Merge `6f73e96` (aprovado pelo João no chat). Conferido: página 200, link no
  rodapé da home, calculadora, Guia e equipe, sitemap, e auditoria `--alertas` do `agencia-prospera` sem alerta (19 páginas).

---

## 9. Como trabalhar (fluxo a cada pedido)

1. Edite o arquivo certo (manual ou `.md` + build — ver tabela da seção 2).
2. Rode `node _scripts/build.mjs` se mexeu em `_conteudo/`, `_modelos/` ou no build.
3. Confira no navegador (as páginas geradas usam caminhos `/assets/…`, então use um
   servidor local: `npx serve .`).
4. **Commit pequeno** em português com prefixo `feat:` / `fix:` / `content:` / `style:` /
   `docs:` / `blog:`, e `git push` na `main` (blog: branch + PR).
5. **Atualize este CLAUDE.md e o README.md.**
6. Avise o dono **o que mudou**.

**Nunca:** quebrar o base64; editar à mão um `.html` gerado; publicar post sem aprovação;
tocar em DNS, e-mail (Google Workspace) ou configurações da conta do GitHub.

**Sempre:** validar a calculadora depois de mexer no JS; explicar as mudanças de forma simples.

---

## 10. Pendências (23/10/2026)

- Ler e aprovar (Merge) os PRs semanais "Blog: …" (primeiro em 26/10/2026).
- ~~Criar a conta do **GoatCounter**~~ ✅ 27/10/2026 (código `prospera-contabil`).
- **Search Console:** ✅ verificado em 25/10/2026 (tag HTML); sitemap enviado e indexação da home
  e do `/blog/` solicitada no mesmo dia. Acompanhar "Desempenho" e "Páginas" nos próximos dias.
- Criar o **Perfil da Empresa no Google** (guia e textos prontos passados no chat em 25/10);
  depois, mandar o link de "Pedir avaliações" para virar um botão no site.
- **Depoimentos:** as sócias vão reunir 3–5 (com autorização) → publicar o bloco comentado.
- ~~**Pacotes**~~ ✅ decididos em 16/11/2026 (sem preço; detalhe no repo privado `agencia-prospera`).
- ~~**Página Quem somos/Equipe**~~ ✅ `equipe.html` (16/11/2026). **Falta:** as fotos dos 3 sócios (depois).

---

## 11. Ambiente local

- Repositório clonado em: `~/Projetos/prospera-landing` (no Mac do dono).
- `git` e `gh` instalados; autenticado como `Boaretto-JAB`. Node 18+ para o build.

## LinkedIn no site (17/11/2026)
- Link para a página da empresa no LinkedIn: rodapé (ícone) da home e de todas as páginas geradas (`_modelos/pagina.html`),
  botão "LinkedIn" na seção Contato da home e `sameAs` do schema.
- **Endereço provisório:** `https://www.linkedin.com/company/prospera-cont%C3%A1bil/` (a URL pública da página ficou
  com acento). Por volta de **17/12/2026** o João corrige a URL no LinkedIn para `prospera-contabil` (sem acento);
  aí trocar aqui em `index.html` e `_modelos/pagina.html` e rodar `node _scripts/build.mjs`.
