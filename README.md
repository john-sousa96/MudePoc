# 💜 Mude - Gestão de Voluntariado

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-3.7.2-02569B?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.0+-0175C2?logo=dart)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-lightgrey)

**Aplicativo mobile para gestão de voluntários e eventos sociais**

*Desenvolvido por alunos da UNIVESP em parceria com a ONG "Por Amor – Ações Sociais"*

</div>

---

## 📖 Sobre o Projeto

O **Mude** é uma solução tecnológica desenvolvida para identificar e resolver as principais dificuldades enfrentadas pelas organizações sociais na gestão de voluntários. 

O aplicativo mobile (Android e iOS) facilita a divulgação e organização de ações sociais, otimizando a gestão administrativa e fortalecendo o engajamento dos voluntários.

### 🎯 Objetivo

Ampliar o alcance e a efetividade das ações sociais através de uma ferramenta acessível, aproveitando a popularização dos smartphones e sua facilidade de uso.

### 🔍 Metodologia

Seguindo o modelo **"Ouvir, Criar e Implementar"** proposto pela UNIVESP:

1. **🎧 Ouvir** - Reuniões de escuta ativa com representantes da ONG para levantamento de necessidades e expectativas
2. **🎨 Criar** - Design do protótipo validado com a ONG, incorporando sugestões para melhorar usabilidade
3. **🚀 Implementar** - Desenvolvimento, testes em dispositivos móveis e ajustes baseados em feedback real dos usuários

---

## ✨ Funcionalidades

### 📅 Calendário de Eventos
- Visualização de eventos em calendário interativo
- Notificações automáticas de eventos próximos
- Filtros e organização por categorias

### 📝 Sistema de Inscrições
- Formulários de inscrição personalizados
- Gerenciamento de participantes
- Confirmação automática de inscrições

### 📍 Check-in com Geolocalização
- Registro preciso da presença dos voluntários
- Validação de localização via GPS
- Comprovação de participação em tempo real

### 🏆 Certificados Automatizados
- Emissão automática de certificados de participação
- Geração de relatórios de presença
- Histórico completo de eventos participados

### 💬 Comunicação Direta
- Canal direto entre voluntários e organização
- Notificações em tempo real
- Atualizações sobre eventos

---

## 🚀 Como Executar

### Pré-requisitos

- Flutter SDK 3.7.2 ou superior
- Dart SDK 3.0+
- Android Studio / Xcode
- Dispositivo físico ou emulador

### Instalação

```bash
# Clone o repositório
git clone https://github.com/RosanaTSF/MudePoc.git
cd MudePoc

# Instale as dependências
flutter pub get

# Execute o aplicativo
flutter run
```

### Build para Produção

```bash
# Android (APK)
flutter build apk --release

# iOS
flutter build ios --release

# Web
flutter build web
```

---

## 🛠️ Tecnologias Utilizadas

- **Framework:** Flutter
- **Linguagem:** Dart
- **Banco de Dados:** SQLite (Sqflite), Sembast (Web)
- **Mapas:** Flutter Map, Latlong2
- **Geolocalização:** Geolocator, Geocoding
- **Calendário:** Table Calendar
- **Gestão de Estado:** StatefulWidget

### 📦 Principais Dependências

```yaml
dependencies:
  flutter_map: ^6.1.0
  geolocator: ^11.0.0
  sqflite: ^2.3.2
  table_calendar: ^3.0.9
  geocoding: ^2.1.1
  image_picker: ^1.0.4
```

---

## 📂 Estrutura do Projeto

```
lib/
├── main.dart              # Ponto de entrada do aplicativo
├── theme.dart             # Temas e estilos globais
├── models/                # Modelos de dados
│   ├── event.dart
│   ├── user_model.dart
│   ├── checkin_model.dart
│   └── registration_model.dart
├── screens/               # Telas do aplicativo
│   ├── login_screen.dart
│   ├── home_screen.dart
│   ├── main_screen.dart
│   ├── event_details_screen.dart
│   ├── event_form_screen.dart
│   ├── checkin_map_screen.dart
│   ├── certificacao_screen.dart
│   └── profile_screen.dart
├── db/                    # Camada de persistência
│   ├── database_service.dart
│   ├── event_database.dart
│   ├── user_database.dart
│   ├── checkin_db.dart
│   └── registration_db.dart
└── services/              # Serviços e lógica de negócio
    └── database_service.dart
```

---

## 🤝 Como Contribuir

Contribuições são sempre bem-vindas! 🎉

1. Faça um Fork do projeto
2. Crie sua Feature Branch (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'feat: adiciona MinhaFeature'`)
4. Push para a Branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

---

## 📱 Plataformas Suportadas

- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

---

## 👥 Equipe

### Projeto Integrador IV - UNIVESP

**Título:** *Conectando a ONG via aplicativo mobile: gestão e segurança dos voluntários*

**Polo:** São Bernardo do Campo e Diadema

### Integrantes

- João Augusto da Gama Carvalho
- John Breno Rodrigues de Sousa
- Kenps Rossi Francisco de Souza
- Lara Libanori Zampollo
- Luiz Henrique de Souza Júnior
- Rodrigo Freire de Santiago
- Rosana Terezinha de Souza Francisco
- Yasmim Raynara da Silveira Silva

### Parceria

Desenvolvido em parceria com a **ONG Por Amor – Ações Sociais**.

---

## 📄 Licença

Este projeto é um trabalho acadêmico desenvolvido para fins educacionais e de impacto social.

---

## 📞 Contato

- **GitHub:** [@RosanaTSF](https://github.com/RosanaTSF)
- **Repositório:** [MudePoc](https://github.com/RosanaTSF/MudePoc)

---

<div align="center">

**Feito com 💜 pela equipe UNIVESP**

*Transformando vidas através da tecnologia e do voluntariado*

</div>
