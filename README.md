# LanScope — Android Network Scanner

> Projeto público de portfólio de [Wellington Oliveira](https://welzim.github.io): um scanner de rede local para Android que junta minhas duas frentes, desenvolvimento Android e segurança da informação.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-000000)
![Tests](https://img.shields.io/badge/Tests-JUnit%20%2B%20Turbine-25A162)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

## O que o app faz

O LanScope descobre os dispositivos conectados na sua rede Wi-Fi, mostra IP, MAC, fabricante e portas abertas comuns, e guarda o histórico de varreduras para você perceber quando um aparelho novo aparece na rede.

- Varredura da sub-rede local com coroutines (rápida e cancelável)
- Lista de dispositivos com IP, hostname, MAC e fabricante
- Checagem de portas comuns (22, 80, 443, 445, 3389, 8080)
- Histórico de varreduras salvo localmente (Room), com destaque para dispositivos novos
- Funciona 100% offline, sem conta e sem enviar dados para fora do aparelho

## Stack e arquitetura

- **Kotlin** + **Jetpack Compose** (Material 3)
- **Clean Architecture** em camadas: `data`, `domain`, `presentation`
- **MVVM** com `StateFlow` e UI unidirecional
- **Coroutines/Flow** para varredura concorrente com limite de paralelismo
- **Room** para histórico, **Hilt** para injeção de dependência
- **Testes**: unitários (JUnit, MockK, Turbine) e de UI (Compose Test)
- **CI**: GitHub Actions rodando testes e lint a cada push

## Como rodar

```bash
git clone https://github.com/welzim/lanscope-android.git
# Abrir no Android Studio e rodar no aparelho ou emulador
./gradlew test
```

## Roadmap

- [ ] Esqueleto do projeto e arquitetura
- [ ] Varredura da sub-rede e lista de dispositivos
- [ ] Detalhes do dispositivo e portas abertas
- [ ] Histórico com Room e alerta de dispositivo novo
- [ ] Testes unitários e de UI
- [ ] CI verde no GitHub Actions
- [ ] Prints e GIF no README

## Autor

**Wellington Oliveira** — desenvolvedor Android (Kotlin), co-fundador da PW System, criador do [Playzao](https://playzao.app.br).
Portfólio: https://welzim.github.io · LinkedIn: https://www.linkedin.com/in/wel-dev/
