# Atlas de Aegis — Release Candidate 001

Baseline A42: `03da66de2b89b8f2424732d19611a3e6a039f1d11cf3fcf8497ac2591e1bfd6a`

> O mapa desta release representa apenas o envelope operacional aprovado. Não representa costa, fronteiras, cidades ou rotas.

## Aegis: enquadramento físico e cartográfico

Aegis possui área canônica de 9.800.000 km². A referência macro-latitudinal é aproximadamente 30°S–7°N, com norte equatorial e sul temperado. Para operações cartográficas, utiliza-se o bounding box 3°N–33,1°S e 12,8°W–1,8°E. Esse retângulo é um envelope de trabalho: não é a costa exata do mesocontinente e não autoriza inferir um polígono costeiro. O contato intercontinental histórico limitado é interpretado como predominantemente marítimo, sem ponte terrestre permanente estabelecida.

**Afirmações:** CLM-004, CLM-005, CLM-006, CLM-007, CLM-010
**Estados:** {"all": "CANONICAL_FACT_EXPLICIT"}

## Formas políticas e limites de representação

Vharaí é uma talassocracia mercantil-sagrada, estruturada pelo Rei-Maré e pelas Casas-Almirante; o rótulo legado ‘Império de Vharaí’ foi retirado do uso corrente. Ardûn é descrito como domínio-confederação; o Baluarte, como ordem-Estado; e a Liga do Vidro, como gerontocracia sacerdotal-mercantil. A release não desenha fronteiras políticas, capitais, cidades ou rotas: o registro A39 não possui coordenadas canônicas aprovadas, e as rotas do HTML legado não foram aprovadas.

**Afirmações:** CLM-013, CLM-014, CLM-015, CLM-016, CLM-021, CLM-023
**Estados:** {"CLM-013": "CANONICAL_FACT_EXPLICIT", "CLM-014": "CANONICAL_FACT_EXPLICIT", "CLM-015": "CANONICAL_FACT_EXPLICIT", "CLM-016": "CANONICAL_FACT_EXPLICIT", "CLM-021": "GOVERNANCE_LIMIT", "CLM-023": "GOVERNANCE_LIMIT"}

## Calendário e ambiguidade cronológica

A base astronômica registra um ciclo orbital de 742,1 dias terrestres equivalentes e um ano local de 627,13 dias locais. A expressão histórica ‘742 ciclos/dias’ encontrada em fontes de Aegis permanece ambígua quanto à unidade. Esta release não converte, corrige nem transforma essa formulação em cronologia factual.

**Afirmações:** CLM-024, CLM-025, CLM-026
**Estados:** {"CLM-024": "CANONICAL_FACT_EXPLICIT", "CLM-025": "CANONICAL_FACT_EXPLICIT", "CLM-026": "UNRESOLVED_CHRONOLOGY"}

## Vhorrath e as quatro igrejas: estados epistemológicos

Vhorrath é um titã conhecido de Aegis. Seu despertar é uma possibilidade futura, não uma catástrofe histórica ocorrida. Os nomes Navegantes, Guardadores do Chão, Irmandades da Brasa e Conclave do Sal são preservados. Detalhes de doutrina, ritual, clero e modelo institucional continuam marcados como proposta de fonte, salvo aprovação separada.

**Afirmações:** CLM-032, CLM-033, CLM-034
**Estados:** {"CLM-032": "CANONICAL_FACT_EXPLICIT", "CLM-033": "FUTURE_POSSIBILITY", "CLM-034": "MIXED_SECTION_STATUS"}

## Proveniência, status e publicação

A Bíblia Mestra v0.6 permanece documento de trabalho, embora blocos internos explicitamente aprovados preservem autoridade própria. Aprovação técnica não implica aprovação canônica, e HTML, mapas renderizados ou arquivos mais recentes não se tornam fontes de autoridade por aparência, data ou posição em pasta. A etapa A40 não foi localizada no fluxo auditado; sua ausência é registrada como dependência, sem substituto inventado. A publicação e a sincronização permanecem etapas separadas desta construção editorial.

**Afirmações:** CLM-001, CLM-002, CLM-003, CLM-030, CLM-031
**Estados:** {"all": "GOVERNANCE_RULE_OR_LIMIT"}
