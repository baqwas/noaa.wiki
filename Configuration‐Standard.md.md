# 🛠️ The `config.toml` Standard

Our system relies on a unified configuration file located in `../swpc/config.toml`. This file ensures that sensitive credentials and environment-specific paths are kept separate from the logic.
## 🔑 Key Variable Logic 
* **Absolute Paths**: Always use `/home/user/...` instead of `${HOME}` to ensure `cron` compatibility. 
* **MQTT Topics**: Centralized in the `[weather_alerts]` and `[mqtt]` sections for easy dashboard integration.
```
# Example logic for new modules
[module_name]
log_dir = "/home/user/path/to/logs"
storage_root = "/home/user/path/to/data"
```