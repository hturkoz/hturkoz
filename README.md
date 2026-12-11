# ![EspoCRM](https://www.espocrm.com/favicon.ico) Extensions Ecosystem for [EspoCRM](https://www.espocrm.com/)

A collection of modular extensions designed to extend [EspoCRM](https://www.espocrm.com/) with reusable features, advanced capabilities and specialized components.

This ecosystem is organized into two categories: **Public Extensions**, available for broader reuse, and **Private Extensions**, which provide specialized functionality and core building blocks for the platform.

---

## 🌍 Public Extensions

Public extensions provide reusable features that can be integrated into different EspoCRM environments.

| Extension | Description |
|---|---|
| [**ext-privacy**](https://github.com/hturkoz/ext-privacy) | Personal data management and mass data erasure. |
| [**ext-calendar**](https://github.com/hturkoz/ext-calendar) | Calendar printing, timeline visualization and common availability slot detection. |
| [**ext-compose**](https://github.com/hturkoz/ext-compose) | Edit and customize generated PDF/SMS documents before printing/sending. |
| [**ext-office**](https://github.com/hturkoz/ext-office) | Export and print documents to Microsoft Word format. |

---

## 🔒 Private Extensions

Private extensions provide specialized components, frameworks and infrastructure used within the EspoCRM ecosystem.

| Extension | Description |
|---|---|
| [**ext-authentication**](https://github.com/hturkoz/ext-authentication) | Multi-provider authentication for application users and portal users ( LDAP / OIDC / eID and/or EspoCRM ). |
| [**ext-instruments**](https://github.com/hturkoz/ext-instruments) | Framework for creating, managing and evaluating psychological, psychometric and biometric assessment instruments, with local LLM integration. |
| [**ext-diagram**](https://github.com/hturkoz/ext-diagram) | Diagram creation and visualization capabilities. |
| [**ext-fields**](https://github.com/hturkoz/ext-fields) | Advanced field types, composite fields and validation mechanisms. |
| [**ext-panels**](https://github.com/hturkoz/ext-panels) | Configurable card-based panels, especially designed for integration with ext-instruments. |

---

## 🏗️ Architecture & Philosophy

The ecosystem follows a modular approach based on the following principles:

- **Modularity** — Each extension addresses a specific functional domain.
- **Reusability** — Components are designed to be reused across multiple applications.
- **Separation of concerns** — Each extension has a clearly defined responsibility.
- **Extensibility** — New capabilities can be introduced without affecting unrelated components.
- **Maintainability** — Independent repositories facilitate development, versioning and maintenance.

---

## 📦 Repository Structure

Each extension is maintained in its own repository.

```text
extensions/
│
├── Public/
│   ├── ext-privacy
│   ├── ext-calendar
│   ├── ext-compose
│   └── ext-office
│
└── Private/
    ├── ext-authentication
    ├── ext-instruments
    ├── ext-diagram
    ├── ext-fields
    └── ext-panels
```

---

## 📖 Documentation

Each extension maintains its own README containing:

- Overview and purpose
- Features and capabilities
- Installation instructions
- Configuration
- Usage examples
- Dependencies

Please refer to the individual repositories for detailed documentation.

---

## 🔐 Access & Availability

Public extensions are openly accessible and intended for broader reuse.

Private extensions are restricted to authorized users and projects.

---

*Built with a modular architecture. Designed for reuse. Made to evolve.*
