<!-- Lab Cloud Computing · GitHub organization profile -->

<p align="center">
  <a href="https://github.com/Lab-Cloud-Computing">
    <img width="100%" alt="Lab Cloud Computing — Distributed Systems · DevOps" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:071426,50:164E63,100:0EA5E9&amp;height=240&amp;section=header&amp;text=LAB%20CLOUD%20COMPUTING&amp;fontSize=42&amp;fontColor=FFFFFF&amp;fontAlignY=36&amp;desc=Distributed%20Systems%20%20%7C%20%20Cloud%20Engineering%20%20%7C%20%20DevOps&amp;descSize=16&amp;descAlignY=56&amp;animation=fadeIn"/>
  </a>
</p>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=21&amp;duration=3000&amp;pause=850&amp;color=0EA5E9&amp;center=true&amp;vCenter=true&amp;width=680&amp;height=50&amp;lines=Build.+Distribute.+Deploy.;Java+%2B+JADE+%2B+Docker;From+concept+to+cloud+infrastructure" alt="Build. Distribute. Deploy.">

**Un laboratoire pédagogique pour construire, comprendre et déployer des systèmes distribués.**

<a href="https://github.com/orgs/Lab-Cloud-Computing/repositories">
  <img src="https://img.shields.io/badge/EXPLORER_LES_PROJETS-0EA5E9?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Explorer les projets">
</a>
<a href="https://github.com/Lab-Cloud-Computing/TP-5-Les-systemes-multi-agents-JADE">
  <img src="https://img.shields.io/badge/TP_5-%E2%86%97_JADE_LAB-0F766E?style=for-the-badge" alt="Voir TP 5 JADE">
</a>

</div>

---

## Mission

Nous expérimentons les technologies du Cloud Computing en développant des applications concrètes, de leur code source jusqu'à leur exécution distribuée. Chaque projet relie les concepts théoriques à une implémentation technique documentée.

| 🧠 Comprendre | ⚙️ Construire | ☁️ Déployer |
|:---|:---|:---|
| Architectures, concurrence, communication et coordination. | Services, agents autonomes et scénarios de test. | Conteneurs, résilience et scalabilité. |

## Projet à la une

<table>
  <tr>
    <td valign="top" width="100%">
      <h3>Campus Cloud Lab &nbsp; · &nbsp; TP 5</h3>
      <p><strong>Systèmes multi-agents sous le Cloud avec JADE</strong></p>
      <p>Une plateforme de réservation intelligente de ressources d'un campus, construite progressivement avec des agents autonomes qui communiquent par messages ACL.</p>
      <p>
        <img src="https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java 17"/>
        <img src="https://img.shields.io/badge/JADE-4.5.0-0E7490?style=flat-square" alt="JADE 4.5.0"/>
        <img src="https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&amp;logo=apachemaven&amp;logoColor=white" alt="Maven"/>
        <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Docker Compose"/>
      </p>
      <a href="https://github.com/Lab-Cloud-Computing/TP-5-Les-systemes-multi-agents-JADE"><strong>Découvrir le code et la documentation ↗</strong></a>
    </td>
  </tr>
</table>

```mermaid
flowchart LR
    E["Étudiant<br/>StudentAgent"] -->|RESERVE| R["Ressource<br/>ResourceAgent"]
    R -->|ACCEPTED / REFUSED| E
    C["Coordinateur<br/>Leader"] -->|PING| R
    R -->|PONG| C
    C -->|ACTIVATE| B["Secours<br/>BackupAgent"]
    subgraph CLOUD["Docker Compose · JADE"]
      R
      C
      B
    end
    classDef client fill:#164E63,color:#fff,stroke:#22D3EE
    classDef node fill:#12345A,color:#fff,stroke:#60A5FA
    classDef backup fill:#725018,color:#fff,stroke:#FBBF24
    class E client
    class R,C node
    class B backup
```

## Parcours des projets Cloud

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 &nbsp; / &nbsp; Docker Fundamentals</h3>
      <p>Création, construction et exécution d'un conteneur simple.</p>
      <img src="https://img.shields.io/badge/COURS-FONDATIONS-64748B?style=flat-square" alt="Fondations du cours"/>
    </td>
    <td width="50%" valign="top">
      <h3>02 &nbsp; / &nbsp; Containerized API</h3>
      <p>Construction d'une image applicative : API REST et MySQL.</p>
      <img src="https://img.shields.io/badge/COURS-FONDATIONS-64748B?style=flat-square" alt="Fondations du cours"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 &nbsp; / &nbsp; Distributed Agent</h3>
      <p>Gestion d'une ressource critique par un agent autonome via ACL.</p>
      <a href="https://github.com/Lab-Cloud-Computing/TP-5-Les-systemes-multi-agents-JADE/tree/0dd1743"><strong>Source ↗</strong></a>
    </td>
    <td width="50%" valign="top">
      <h3>04 &nbsp; / &nbsp; Concurrency</h3>
      <p>Demandes concurrentes, file d'attente FIFO et synchronisation.</p>
      <a href="https://github.com/Lab-Cloud-Computing/TP-5-Les-systemes-multi-agents-JADE/tree/47f6683"><strong>Source ↗</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>05 &nbsp; / &nbsp; Logical Clocks</h3>
      <p>Horloges de Lamport et ordre logique des événements.</p>
      <a href="https://github.com/Lab-Cloud-Computing/TP-5-Les-systemes-multi-agents-JADE/tree/05e6531"><strong>Source ↗</strong></a>
    </td>
    <td width="50%" valign="top">
      <h3>06 &nbsp; / &nbsp; Leader Election</h3>
      <p>Échange des identifiants et élection d'un leader par Bully simplifié.</p>
      <a href="https://github.com/Lab-Cloud-Computing/TP-5-Les-systemes-multi-agents-JADE/tree/da35828"><strong>Source ↗</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>07 &nbsp; / &nbsp; Fault Tolerance</h3>
      <p>Surveillance Heartbeat et activation d'un agent de secours.</p>
      <a href="https://github.com/Lab-Cloud-Computing/TP-5-Les-systemes-multi-agents-JADE/tree/9034ba0"><strong>Source ↗</strong></a>
    </td>
    <td width="50%" valign="top">
      <h3>08 &nbsp; / &nbsp; Cloud Deployment</h3>
      <p>Déploiement Docker Compose et réplication horizontale des agents.</p>
      <a href="https://github.com/Lab-Cloud-Computing/TP-5-Les-systemes-multi-agents-JADE/tree/d57761d"><strong>Source ↗</strong></a>
    </td>
  </tr>
</table>

## Technologies

<div align="center">
  <p>
    <img src="https://skillicons.dev/icons?i=java,maven,docker,git,github&amp;theme=dark" alt="Java, Maven, Docker, Git et GitHub"/>
  </p>

  <img src="https://img.shields.io/badge/JADE-Multi--Agent_Systems-0891B2?style=flat-square" alt="JADE"/>
  <img src="https://img.shields.io/badge/ACL-Agent_Communication-0F766E?style=flat-square" alt="ACL"/>
  <img src="https://img.shields.io/badge/Compose-Container_Orchestration-2563EB?style=flat-square" alt="Compose"/>
</div>

| Domaine | Concepts étudiés |
|---|---|
| **Cloud computing** | Conteneurs, services distribués, portabilité |
| **Systèmes multi-agents** | Java/JADE, messages ACL, behaviours |
| **Systèmes distribués** | Concurrence, Lamport, élection, heartbeat |
| **DevOps** | Maven, Docker, Compose, Git, documentation |

## Notre méthode

```mermaid
flowchart LR
    A["Comprendre"] --> B["Concevoir"] --> C["Implémenter"] --> D["Tester"] --> E["Déployer"] --> F["Documenter"]
    classDef step fill:#124766,color:#FFFFFF,stroke:#38BDF8
    class A,B,C,D,E,F step
```

Nous privilégions des projets reproductibles, du code clair, des diagrammes explicites et des scénarios de test qui montrent comment les concepts étudiés prennent vie.

## Contribution

1. Choisir un projet du laboratoire.
2. Créer une branche dédiée et implémenter la modification.
3. Tester le fonctionnement et compléter la documentation.
4. Proposer une Pull Request.

<p align="center">
  <a href="https://github.com/orgs/Lab-Cloud-Computing/repositories"><img src="https://img.shields.io/badge/TOUS_LES_REPOSITORIES-18181B?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Tous les repositories"/></a>
</p>

<p align="center">
  <strong>Lab Cloud Computing</strong><br/>
  <sub>Learn · Build · Distribute · Deploy</sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:071426,50:164E63,100:0EA5E9&amp;height=115&amp;section=footer" width="100%" alt="Pied de page décoratif"/>

