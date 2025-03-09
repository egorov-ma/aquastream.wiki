```mermaid
gantt
    title AquaStream Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b

    section Infrastructure
    CI/CD Setup          :done, 2025-03-01, 2025-03-15
    Docker Containers    :active, 2025-04-01, 2025-04-15
    Kubernetes Deployment:2025-05-01, 2025-05-20

    section API Gateway
    Develop API Gateway :2025-04-05, 2025-04-25
    Integration Tests   :2025-05-10, 2025-05-30
    Performance Tuning  :2025-06-01, 2025-06-15

    section Authentication
    OAuth2 & JWT        :2025-04-10, 2025-04-30
    Security Audits     :2025-05-15, 2025-05-31

    section Microservices
    Service Development :2025-04-20, 2025-05-20
    Integration        :2025-05-25, 2025-06-10
    Testing & Monitoring:2025-06-15, 2025-06-30

    section Monitoring & Testing
    Grafana & Prometheus:2025-05-15, 2025-06-10
    Automated Tests     :2025-06-15, 2025-07-01
    Final QA & Release :2025-07-05, 2025-07-20
    ```


<table>
    <tr>
        <th></th>
        <th>January</th>
        <th>February</th>
        <th>March</th>
        <th>April</th>
        <th>May</th>
        <th>June</th>
        <th>July</th>
    </tr>
    <tr>
        <td style="color:#1E90FF;"><b>Infrastructure</b></td>
        <td></td>
        <td></td>
        <td style="background-color:#ADD8E6;">CI/CD Setup</td>
        <td style="background-color:#FFD700;">Docker Containers</td>
        <td style="background-color:#ADD8E6;">Kubernetes Deployment</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td style="color:#FFA500;"><b>API Gateway</b></td>
        <td></td>
        <td></td>
        <td></td>
        <td style="background-color:#FFD700;">Develop API Gateway</td>
        <td style="background-color:#FFD700;">Integration Tests</td>
        <td style="background-color:#FFD700;">Performance Tuning</td>
        <td></td>
    </tr>
    <tr>
        <td style="color:#32CD32;"><b>Authentication</b></td>
        <td></td>
        <td></td>
        <td></td>
        <td style="background-color:#90EE90;">OAuth2 & JWT</td>
        <td style="background-color:#90EE90;">Security Audits</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td style="color:#DC143C;"><b>Microservices</b></td>
        <td></td>
        <td></td>
        <td></td>
        <td style="background-color:#FFB6C1;">Service Development</td>
        <td style="background-color:#FFB6C1;">Integration</td>
        <td style="background-color:#FFB6C1;">Testing & Monitoring</td>
        <td></td>
    </tr>
    <tr>
        <td style="color:#8A2BE2;"><b>Monitoring & Testing</b></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td style="background-color:#DDA0DD;">Grafana & Prometheus</td>
        <td style="background-color:#DDA0DD;">Automated Tests</td>
        <td style="background-color:#DDA0DD;">Final QA & Release</td>
    </tr>
</table>