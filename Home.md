Welcome to the Python 3 Optimized Kali-Linux Exploit Tools!

Here's the updated Wiki with the name **Py3 Optimized Kali Exploit Tools**. This reflects the project's focus on Python 3 optimization and maintains a modular, extensible design.

---

# Py3 Optimized Kali Exploit Tools Wiki

Welcome to the **Py3 Optimized Kali Exploit Tools Wiki**! This project is a Python 3-based toolset that provides network exploitation and scanning functionalities designed for penetration testers, security researchers, and developers.

---

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Usage](#usage)
- [Modules](#modules)
- [Logging and Reports](#logging-and-reports)
- [Contributing](#contributing)
- [FAQ](#faq)

---

## Overview

**Py3 Optimized Kali Exploit Tools** is a Python 3 package that includes modular tools for:

- **Nmap Scans**: Perform customizable network scans on target hosts.
- **BeEF-Like Exploits**: Inject JavaScript payloads into specified web targets.
- **SQLMap Integration**: Automate SQL injection testing with SQLMap directly from Python.

Each tool is configurable and can be run independently or through the interactive main program. All actions are logged to a local database, and detailed reports are generated for review and analysis.

---

## Getting Started

### Prerequisites

- **Python 3.6+**: The project requires Python 3.6 or later.
- **Git**: For cloning the repository.
- **Dependencies**: Listed in `requirements.txt`, including `pyyaml`, `requests`, and `python-nmap`.

### Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/yourusername/py3_optimized_kali_exploit_tools.git
   cd py3_optimized_kali_exploit_tools
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set Up Environment Variables**:
   - Create a `.env` file in the `config/` directory for any sensitive data, such as API keys.
   - Define specific settings in `config.yaml`.

4. **Run the Application**:
   Launch the interactive menu to choose a tool:
   ```bash
   python main.py
   ```

---

## Configuration

The configuration files provide an easy way to set targets and options for each module.

### Configuration Files

1. **`config.yaml`**: Specifies tool options, targets, and scan parameters.
2. **`secrets.env`**: Stores environment variables for sensitive information (e.g., API keys, tokens).

### Example `config.yaml`

```yaml
nmap:
  targets: ["192.168.1.1", "192.168.1.2"]
  scan_type: "-sS -Pn"

beef:
  target_url: "http://example.com"
  payload: "alert('BeEF attack')"

sqlmap:
  target_url: "http://example.com/vulnerable"
  options: "--batch --dbs"
```

### Example `secrets.env`

```plaintext
API_KEY=your_api_key_here
SECRET_KEY=your_secret_key_here
```

> **Note**: Keep your sensitive information in `secrets.env` secure and avoid committing it to public repositories.

---

## Usage

### Interactive Menu

Running `main.py` presents an interactive menu for selecting and running specific tools:

```bash
python main.py
```

#### Menu Options

1. **Run Nmap Scan**: Executes a network scan on defined targets.
2. **Run BeEF Exploit**: Injects JavaScript payloads into specified target URLs.
3. **Run SQLMap**: Performs SQL injection testing on vulnerable endpoints.
4. **Exit**: Exit the application.

### Running Modules Independently

Each tool can also be executed individually from the command line:

```bash
python exploits/nmap_scan.py         # Run Nmap scan
python exploits/beef.py              # Run BeEF-like exploit
python exploits/sqlmap_wrapper.py     # Run SQLMap integration
```

---

## Modules

### Nmap Module (`nmap_scan.py`)

The **Nmap module** performs scans on specified hosts. Options such as scan type (e.g., SYN scan) can be configured in `config.yaml`.

**Example Usage**:
```bash
python exploits/nmap_scan.py
```

### BeEF Module (`beef.py`)

The **BeEF-like module** injects JavaScript payloads into specified URLs. You can customize the payload and target URL in `config.yaml`.

**Example Usage**:
```bash
python exploits/beef.py
```

### SQLMap Module (`sqlmap_wrapper.py`)

The **SQLMap module** automates SQL injection testing. This module uses the SQLMap CLI but is wrapped in Python for seamless configuration and logging.

**Example Usage**:
```bash
python exploits/sqlmap_wrapper.py
```

---

## Logging and Reports

All tool actions are logged to a local SQLite database. Logs and reports can be accessed to review past actions and results.

### Database Logger

The `db_logger.py` utility records each action, including timestamps, tool names, and messages, making it easy to track the results of each operation.

**Log Database**: A SQLite database file (`logs.db`) stores all activity. You can query this file for detailed log records.

### Report Generation

Generated reports are saved in the `/reports` folder, organized by tool and timestamp. Use these reports for documentation or analysis of penetration test results.

---

## Contributing

Contributions are welcome! To get started:

1. **Fork the Repository**: Create your own fork and clone it locally.
2. **Create a New Branch**: Make your feature or bug fix changes on a new branch.
3. **Submit a Pull Request**: Open a pull request to the `main` branch of the original repository.

For feature requests, suggestions, or bug reports, please open an issue on GitHub.

---

## FAQ

### Q1: Can I add more tools to this package?

**A**: Absolutely! This package is designed to be modular. To add new tools, create a new Python file in the `exploits` directory, and update `main.py` to include it in the menu.

### Q2: How do I update target configurations?

**A**: Update `config/config.yaml` to modify target URLs, IPs, scan types, and SQLMap options. These settings will automatically be applied each time you run the tool.

### Q3: What do I do if I encounter permission issues?

**A**: Some tools may require elevated privileges (e.g., Nmap for certain scan types). Try running the program with `sudo` if you encounter permissions errors, but be cautious and only do this on authorized systems.

### Q4: Can I store multiple configurations?

**A**: Yes, create different versions of `config.yaml` for each set of targets and options, and specify which configuration file to use by setting the `CONFIG_PATH` environment variable before running.

---

Thank you for using **Py3 Optimized Kali Exploit Tools**! If you have further questions, feel free to open an issue or reach out through GitHub. Happy testing and stay secure!
