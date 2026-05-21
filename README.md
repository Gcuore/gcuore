sharing is caring 

https://gcuore.com

**Avvio automatico della VM Windows10**

Per avviare automaticamente il container all'boot della macchina (VM/host), ho aggiunto uno script di avvio e una unit systemd nel repository:

- File script: [windows10vm/start-windows10vm.sh](windows10vm/start-windows10vm.sh)
- Unit systemd: [windows10vm/windows10vm.service](windows10vm/windows10vm.service)

Installazione (esegui come root o con sudo):

```bash
sudo cp windows10vm/start-windows10vm.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/start-windows10vm.sh
sudo cp windows10vm/windows10vm.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now windows10vm.service
```

Note importanti:
- Lo script avvia il container in background (`-d`) e assegna il nome `windows10-vm` (rimuovendo `--rm` e `-it` dalla riga originale) così il servizio può gestirlo. Se vuoi mantenere `--rm` o `-it`, dimmelo e adatto la configurazione.
- Assicurati che Docker sia installato e che il dispositivo `/dev/kvm` sia disponibile sull'host.
