# WF-01 — alert → szkic incydentu

**Cel:** alert z Alertmanagera tworzy issue na GitHubie, a `resolved` je komentuje i zamyka.
Powtórzony alert nie tworzy duplikatu (rozpoznanie po `fingerprint`).

**Zakres tej wersji:** wzbogacenie o wartość metryki z Prometheusa. Logi z dc-srv-03 będą dodane po przygotowaniu konta `n8n-bot`.

## Wdrożenie
1. Utwórz **prywatne** repo `dc-ops-incidents` i token fine-grained (tylko to repo, Issues: read and write).
2. Wygeneruj token webhooka na mon1:
   ```bash
   openssl rand -hex 32 | sudo tee /etc/alertmanager/n8n_webhook_token >/dev/null
   sudo chown root:alertmanager /etc/alertmanager/n8n_webhook_token
   sudo chmod 640 /etc/alertmanager/n8n_webhook_token
   ```
3. W n8n: import `n8n/workflows/wf-01-alert-to-incident.json`.
4. Credentials:
   - *Header Auth* dla węzła `Alertmanager`: nazwa `Authorization`, wartość `Bearer <token z pliku>`.
   - *GitHub API* dla węzłów `Otwarte issues`, `Utworz issue`, `Komentarz`, `Zamknij issue`.
5. W węźle `Konfiguracja i alerty` sprawdź `REPO`. Opublikuj (aktywuj) workflow.
6. Wdróż `configs/alertmanager/alertmanager.yml` (kopia starego pliku, potem `amtool check-config`, restart).
   Przed restartem przenieś URL Slacka do `/etc/alertmanager/slack_webhook_url`.

## Test prawdziwym alertem
1. Na dc-srv-02: `sudo systemctl stop node_exporter`.
2. Po ok. 2 minutach: wiadomość na Slacku i nowe issue `[HostDown] 10.20.20.12:9100`.
3. `sudo systemctl start node_exporter`. Issue powinno dostać komentarz i się zamknąć (nawet po ok. 5 minutach, `group_interval`).
4. Wyniki i zrzuty zapisz jako `AUT-002`.

## Diagnostyka
| Objaw | Sprawdź |
| --- | --- |
| 403 w logach Alertmanagera | Token w pliku i w credential (z prefiksem `Bearer `) |
| 404 | Workflow nieaktywny |
| 500 | *Executions* w n8n: token GitHub, nazwa repo |
| Metryka „niedostępna” | Łączność kontenera z `host.docker.internal:9090`, firewall |
