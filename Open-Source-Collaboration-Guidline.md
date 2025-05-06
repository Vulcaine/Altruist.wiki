# 🤝 Contributing to Altruist

Welcome, and thank you for your interest in contributing to Altruist – a high-performance real-time game server framework!

Whether you're fixing bugs, improving docs, or building new modules, your contributions are valuable and appreciated. This guide outlines the best practices and standards for collaborating on this project.

## 🧭 Project Scope
Altruist is organized into multiple modules (e.g., Core, Redis, ScyllaDB, Gaming, Movement, Autosave). Each module is released independently but versioned, built and maintained collectively in a monorepo.

**We strive to keep the framework:**
- Extensible
- Maintainable
- Developer-friendly
- High-performance for real-time applications

## 📦 Repository Structure

```
Altruist/
│
├── Altruist/
│   ├── Core/
│   ├── EFCore/
│   ├── Redis/
│   ├── ScyllaDB/
│   ├── Gaming/
│   │   ├── Movement/
│   │   ├── Inventory/
│   │   └── Autosave/
│   └── ... (other framework modules)
│
├── Examples/
│   └── ... (playable sample projects)
│
├── Tests/
    └── ... (unit & integration test projects)
```

## How to Contribute
**1. Fork and Clone the Repo**

```bash
git clone https://github.com/yourusername/Altruist.git
cd Altruist
```

**2. Create a New Branch**
```bash
git checkout -b feature/my-awesome-feature
```
**3. Make Your Changes**
- Follow the existing code style (C#, XML docs, etc.)
- Place new modules under appropriate folders (e.g., Gaming/NewModule/Core)
- Prefer composition over inheritance where possible
- Write unit tests for core logic inside the `Tests` module

**4. Run the Tests**

```bash
dotnet test
```
> Make sure all tests pass and new ones are added if you're adding logic.

**5. Format and Lint**
Ensure consistent formatting via:
```bash
dotnet format
```

## 🧪 Code and PR Guidelines

- Provide a clear title and description
- Reference related issues if applicable
- For large changes, please open a draft PR early for feedback
- Follow our commit message style (e.g., `fix:`, `feat:`, `docs:`)
- ✅ Using AI tools (like GitHub Copilot or ChatGPT) is highly encouraged to speed up development, improve code quality, and streamline documentation

> Just make sure the final contribution is understandable, maintainable, and reviewed by a human.

## 💬 Discussions & Support
- For bugs or issues, open a [GitHub Issue](https://github.com/Vulcaine/Altruist/issues)
- For general questions or architecture discussion, use [GitHub Discussions](https://github.com/Vulcaine/Altruist/discussions)
- We welcome feature suggestions — open an issue with `[proposal]` in the title

## 🔐 Code of Conduct
We follow the [Contributor Covenant](https://www.contributor-covenant.org/). Be respectful, constructive, and inclusive.

## 🙌 Thank You

Every contribution helps improve the ecosystem. Thanks for making Altruist better for the entire developer and game community! 🎮