<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Terbangin: flight and hotel booking app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=flat-square)](#tech-stack)

Terbangin is a travel booking interface. The home screen shows upcoming flight tickets and hotels, a search screen finds tickets, and a ticket view presents the boarding pass with route, time and price.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample tickets, not a booking service.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

A boarding pass is a dense card with a strict layout. This project practises drawing it in Flutter, with notched edges and dashed separators, and uses GetX for navigation and gap for spacing.

## Features

**Trips**
- Home with upcoming flights and hotel cards.
- Search screen to find tickets.
- Ticket screen with a boarding-pass card, taxes included.

**Navigation**
- Bottom navigation for Home, Search, Ticket and Profile.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.1.0 <4.0.0`) |
| State management | GetX |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.13 or a later 3.x release (Dart SDK `>=3.1.0 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/terbangin.git
cd terbangin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
