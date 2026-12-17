![Marcin Przybylski — Cybersecurity i DevSecOps, Warszawa](assets/header.svg)

<div align="center">

[LinkedIn](https://www.linkedin.com/in/marcin-przybylski-522814312/) · [E-mail](mailto:marmaurprzybylski@gmail.com) · [Repozytoria](https://github.com/MMaurycy?tab=repositories)

</div>

## `$ whoami`

Cześć, jestem Marcin. Zajmuję się bezpieczeństwem aplikacji i serwerów Linux. Lubię moment, w którym z pytania „dlaczego to znowu się stało?” powstaje skrypt, który następnym razem wykryje problem za mnie.

Na co dzień rozwijam standardy skanowania kodu, automatyzuję kontrole w CI/CD i zarządzam podatnościami. Po godzinach sprawdzam, co da się zbudować na jednym laptopie. Razem z zespołem uruchomiliśmy na nim cały proces od zmiany kodu po podpisanie obrazu kontenera.

## `$ ls ~/projects`

### [01 · Laboratorium DevSecOps](https://github.com/MMaurycy/CI-CD-Jenkins-SonarQube-GitLab)

**Co powinno zatrzymać wydanie aplikacji?** W ramach projektu zespołowego na Politechnice Rzeszowskiej zbudowaliśmy lokalne środowisko CI/CD w kontenerach Podmana bez uprawnień roota. Pipeline sprawdza jakość kodu, szuka sekretów i skanuje obraz pod kątem podatności. Nieudana kontrola blokuje wydanie. W naszych testach pełny proces dla gałęzi `main`, wraz z podpisaniem wydania, trwał **53–74 s**.

`GitLab CE` `Jenkins` `SonarQube` `Gitleaks` `Trivy` `Cosign` `Podman`

### [02 · Netwatch](https://github.com/MMaurycy/netwatch)

**Co dzieje się w mojej sieci?** Piszę w Pythonie monitor sieciowy, który pozwala sprawdzać połączenia, porty i urządzenia widoczne w sieci lokalnej.

`Python` `Linux` `Networking`

### [03 · WSP Solver](https://github.com/MMaurycy/wsp)

**Jak rozmieścić gości przy stołach, gdy każdy ma inne preferencje?** W pracy inżynierskiej połączyłem algorytmy optymalizacji, w tym Tabu Search, z REST API i interaktywnym planem stołów. Można porównać wyniki różnych algorytmów i zobaczyć, jak zmienia się układ sali.

`Python` `FastAPI` `Streamlit` `PostgreSQL` `Docker`

## `$ systemctl status work.service`

**IS Cybersecurity / DevSecOps Engineer** · Toyota Central Europe · od lipca 2025, początkowo na praktykach

- **Bezpieczeństwo kodu** — opracowałem standard skanowania w SonarQube i zintegrowałem go z Jenkinsem. Zmiany, które nie spełniają kryteriów jakości, nie przechodzą do wdrożenia.
- **Infrastruktura Linux** — po samodzielnej migracji SUSE Multi-Linux Manager zarządzam aktualizacjami serwerów Oracle Linux i Ubuntu. Weryfikuję podatności i wdrażam poprawki.
- **Niezawodność** — napisałem skrypty porównujące konfiguracje węzłów HAProxy. Pomagają wykrywać różnice w regułach ruchu przed przełączeniem usług.
- **Bezpieczeństwo poczty** — stworzyłem w Pythonie narzędzie do analizy raportów DMARC. Wskazuje błędy SPF i DKIM oraz pomaga znaleźć nieautoryzowane źródła wysyłki.

## `$ neofetch`

<img alt="neofetch" src="assets/neofetch.svg">

Studiuję na **Politechnice Rzeszowskiej im. Ignacego Łukasiewicza**. W Kole Naukowym Machine Learning byłem administratorem serwerów koła i współtworzyłem rozwiązanie wspierające diagnostykę weterynaryjną. Interesuje mnie też wykorzystanie AI do automatyzacji codziennej pracy.

<details>
<summary><strong>$ tail -f interests.log</strong> · dane, uczenie maszynowe i hackathony</summary>

- [Mückenkiller · 9th CASSINI Hackathon](https://github.com/MMaurycy/9th-CASSINI-Hackathon-Space-for-Healthcare) — zespołowy projekt o ryzyku chorób przenoszonych przez komary.
- [Rynek złota w latach 2013–2025](https://github.com/MMaurycy/gold-market-analisys) — analiza w R. Jak zmienia się rola złota w okresach niepewności? Modele VAR, GARCH i SVAR.
- [Analiza map nacisku stóp](https://github.com/MMaurycy/Analiza-PCA-Map-Nacisku-Stop) — zastosowanie analizy głównych składowych (PCA).
- [Uczenie ze wzmocnieniem](https://github.com/MMaurycy/Uczenie-ze-Wzmocnieniem-Q-learning-DQN-Taxi-LunarLander) — Q-learning i DQN w środowiskach Taxi i LunarLander.

</details>

## `$ ls -la /stack/`

| Obszar | Narzędzia i technologie |
|:--|:--|
| `security` | SonarQube, Gitleaks, NeuVector, Nessus, OWASP ZAP, Microsoft Defender for Endpoint |
| `infra` | Oracle Linux, Ubuntu, SUSE Multi-Linux Manager, Salt, HAProxy, Palo Alto, Hazelcast |
| `ci-cd` | Git, GitLab, Jenkins, Azure DevOps, Docker, Podman, Playwright |
| `monitoring` | Nagios, Prometheus, Grafana, ELK |
| `code` | Python, Bash, SQL, R, FastAPI, Streamlit |
| `data` | PostgreSQL, MySQL, SQL Server, Oracle APEX, RStudio |

## `$ cat /etc/contact.conf`

Chcesz porozmawiać o DevSecOps, bezpieczeństwie aplikacji albo którymś z projektów? Napisz do mnie.

[marmaurprzybylski@gmail.com](mailto:marmaurprzybylski@gmail.com) · [LinkedIn](https://www.linkedin.com/in/marcin-przybylski-522814312/) · [Wszystkie repozytoria](https://github.com/MMaurycy?tab=repositories)

```console
$ exit
Dzięki za odwiedziny! 👋
Connection to marcin@warsaw closed.
```
