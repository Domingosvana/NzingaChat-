# NzingaChat 

**NzingaChat** é um assistente de Inteligência Artificial multimodal de alto desempenho para Android. Focado em produtividade e criatividade, o app integra o poder do **Google Gemini** com uma arquitetura robusta e sincronização em tempo real.

---

## 📱 Visual do Projeto


## 🎬 Demo em Ação

<div align="center">
  <img src="screenshots/nzingachatvideo.gif" alt="Demo do NzingaChat" width="300"/>
</div>

---


| Tela Inicial | Interface de Chat | Galeria de Criações |
|:---:|:---:|:---:|
| ![Home](screenshots/nzinga1.jpeg) | ![Chat](screenshots/nzinga2.jpeg) | ![Gallery](screenshots/nzinga3.jpeg) |

| Funcionalidades | Menu Lateral | Outras Telas |
|:---:|:---:|:---:|
| ![Features](screenshots/nzinga4.jpeg) | ![Menu](screenshots/nzinga5.jpeg) | ![Extra](screenshots/nzinga6.jpeg) |

---

## 🚀 Funcionalidades Principais

### 1. Inteligência Artificial Multimodal
- **Processamento de Imagens e Documentos**: Envie fotos ou arquivos para a IA analisar, descrever ou editar.
- **Streaming em Tempo Real**: Respostas fluidas com efeito de digitação instantânea.
- **Níveis de Raciocínio**: Escolha entre modos *Flash* (rápido), *Equilibrado* ou *Profundo* (analítico).

### 2. Sincronização Híbrida (Offline-First)
- **Room + Firestore**: Seus dados são salvos localmente e sincronizados automaticamente com a nuvem quando houver conexão.
- **WorkManager**: Sincronização inteligente em segundo plano para economizar bateria e dados.
- **Multi-dispositivo**: Comece uma conversa no telemóvel e continue em outro dispositivo instantaneamente.

### 3. Criatividade e Gestão
- **Geração de Imagens**: Use comandos como `/gerar` ou `/imagem` para criar arte digital via IA.
- **Galeria Privada**: Gestão completa das imagens geradas com opção de exportação para a galeria do sistema.
- **Organização de Histórico**: Fixe conversas importantes e pesquise rapidamente entre chats antigos.

## 🛠️ Stack Tecnológica

- **Linguagem**: Kotlin (Coroutines, Flow)
- **UI**: Jetpack Compose + Material 3
- **Persistência**: Room Database & Firebase Firestore
- **DI**: Koin
- **Networking**: Ktor Client
- **IA**: Gemini AI API
- **Imagens**: Coil 3

## 🏗️ Arquitetura

O projeto utiliza **Clean Architecture** seguindo o padrão **MVVM**, garantindo que a lógica de negócio esteja isolada da interface e facilitando a testabilidade e escalabilidade do código.

---

Desenvolvido por **Domingos Vana**
