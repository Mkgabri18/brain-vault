## Set .wslconfig

In `C:user\user\<user_name>` , if not exist , create it file `.wslconfig`

```bash
[wsl2]
# --- SYSTEM RESOURCES ---
memory=3GB
processors=6

# --- NETWORK & CONNECTIVITY ---
localhostForwarding=true
networkingMode=mirrored

# --- OPTIMIZATION
autoMemoryReclaim=gradual
vmIdleTimeout=60000
```

After saver must run `wsl --shutdown` to apply changes.
