# Sprint — LanScope Android (projeto exemplar de portfólio)

Objetivo: repositório público que prova, com código aberto, o que as vagas Android pleno pedem — Compose, Clean Architecture, Coroutines, Room, Hilt, testes automatizados e CI. Ao final, CV e GitHub podem afirmar testes e CI com prova clicável.

## Regras
- Nada de funcionalidade fora do escopo: o valor é qualidade e prova, não tamanho.
- Cada etapa termina com commit e CI verde (a partir da etapa 2).
- Testes nascem junto com o código, não no fim.
- README atualizado a cada etapa concluída (checkbox do roadmap).

## Etapa 1 — Esqueleto
- Projeto Android Studio: Kotlin, Compose, Material 3, minSdk 26
- Módulos/pacotes: data, domain, presentation
- Hilt configurado, tema do app, tela inicial vazia
- Aceite: app abre no aparelho e no emulador

## Etapa 2 — Varredura
- Descobrir IP local e sub-rede, varrer hosts com coroutines e limite de paralelismo
- Lista de dispositivos encontrados (IP, hostname) com estado de carregamento e cancelamento
- Testes unitários do cálculo de sub-rede e do scanner (com fakes)
- GitHub Actions: build + testes + lint
- Aceite: varredura real na rede de casa, CI verde

## Etapa 3 — Detalhes e portas
- Tela de detalhe: MAC, fabricante (base local simples), portas comuns abertas
- Testes do verificador de portas
- Aceite: detalhe correto de um roteador e de um PC na rede

## Etapa 4 — Histórico
- Room: salvar varreduras e dispositivos, destacar dispositivo novo
- Testes do repositório e do ViewModel (Turbine)
- Aceite: segunda varredura marca o que mudou

## Etapa 5 — Polimento e prova
- Teste de UI da tela principal (Compose Test)
- Prints e GIF no README, badges de CI/testes
- Release v1.0 com APK assinado anexado
- Aceite: README vende o projeto em 30 segundos

## Depois (opcional)
- Firebase Crashlytics no app para poder afirmar Firebase no CV
- Versão em inglês do README
