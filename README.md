# NeoFleet

**Manage and monitor a fleet of Neo4j instances**

NeoFleet is an open-source, web-based control plane to create, manage, monitor, and clone multiple **Neo4j Community Edition** instances running in Docker.

---

## 🚀 Overview

NeoFleet provides a unified UI and API for operating multiple Neo4j instances on a single host or server.  
It is designed for developers, data engineers, and teams who need fast iteration, isolation, and visibility without Neo4j Enterprise tooling.

With NeoFleet, you can:
- Spin up Neo4j instances in seconds
- Clone existing databases for testing and experimentation
- Monitor logs and runtime state in real time
- Manage ports, volumes

---

## ⭐ Features

✔️ List all Neo4j instances (running and stopped)   
✔️ Create Neo4j Community Edition instances   
✔️ Start, stop, restart instances by name   
✔️ Delete instances cleanly   
✔️ Discover and display HTTP & Bolt ports   
✔️ Clone an existing Neo4j instance into a new one   
✔️ Instance runtime status (running / stopped)    
✔️ View Neo4j server logs   
✔️ Persistent metadata store via **SQLite**    
✔️ Configuration templates (e.g. APOC, GDS plugins)    

---

## 📦 Getting Started

### Prerequisites

- Docker & Docker Compose

### Quick Start

```bash
git clone https://github.com/dhiaaeddine16/NeoFleet.git
cd neofleet
docker compose up -d
```

UI: http://localhost:3000   
API: http://localhost:8000   

## 🤝 Contributing

Contributions are welcome!
Please open issues, suggest features, or submit pull requests.

## License

MIT License

