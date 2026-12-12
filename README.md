# FisioHub

Documentação, governança e mapa do ecossistema FisioHub. O código de cada produto vive no próprio repositório.

## Mapa do ecossistema

| Camada | Repositório | Papel |
| --- | --- | --- |
| Produtos | `pilatesvision` | SaaS para clínicas de Pilates |
| Produtos | `fisio-ai-academy` | Plataforma da FISIOIA Academy (inclui o lab de anatomia lombar e a UI original da FisioHub Academy) |
| Produtos | `TutoFisioIA` | Tutor por competências |
| Produtos | `fisioachei` | Marketplace de fisioterapeutas |
| Produtos | `cura-ia-assess` | Avaliação de feridas por foto |
| Produtos | `facescan-ai` | Análise facial para estética |
| Produtos | `physiotech-command-center` | Gestão da Physiotech Store |
| Motores | `fisiovision` | Movimento, postura e anatomia |
| Motores | `fisiotube-ai` | Vídeo científico e agentes de conteúdo |
| Pesquisa | `Radar-de-Editais` | Editais de fomento |
| Pesquisa | `evidencia-lab-amstar2` | Ensino de AMSTAR-2 |
| Base | `Rodrigo-AI-OS` | Orquestrador pessoal, gateway de IA e Executa AI |
| Base | `Fisio-Hub` | Este repositório: documentação e governança |
| Base | `rodrigo-skills` | Fonte única das skills do Claude (a criar) |

## O que está aqui

- `docs/`: diretrizes (open source first), memória e roadmap do Innovation Lab.
- `agents/`: definições de agentes de produto.
- `dashboard/` e `pilates-5/`: páginas estáticas de apoio.
- `virallab-ai/`: estúdio de vídeo em Python, **temporário** — vai para o `fisiotube-ai` na fase 3 da reorganização.

## Para onde foi o que saiu daqui (dez/2026)

- Executa AI → `Rodrigo-AI-OS/projects/executa-ai`
- UI da FisioHub Academy e proposta do MVP → `fisio-ai-academy/legacy/fisiohub-academy-ui` e `fisio-ai-academy/docs`
