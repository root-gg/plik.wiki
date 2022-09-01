Hi to enable you plik as a system service (not i a docker) create a file called:

/etc/systemd/system/plikd.service

`[Unit]
Description=Plik File Sharing Service
After=network.target systemd-journald-dev-log.socket

[Service]
User=www-data
Group=www-data
ExecStart=/dominios/adycoaduanas.com/plik/plik/server/plikd
WorkingDirectory=/dominios/adycoaduanas.com/plik/plik/server
Restart=on-failure
RestartSec=5
SuccessExitStatus=3 4
RestartForceExitStatus=3 4

# Hardening
ProtectSystem=full
PrivateTmp=true
SystemCallArchitectures=native
MemoryDenyWriteExecute=true
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
`