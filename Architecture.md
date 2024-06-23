The system architecture for the infrastructure of our project

# Backend System Architecture
## ~~Version 1.0~~ (06.06.2024)
![backend_architecture drawio](https://github.com/IU-Capstone-Project-2024/MoniDorm/assets/60219583/1a236088-c4b3-4f17-83fe-3943752ef468)

## Version 2.0 (23.06.2024)
![backend drawio (1)](https://github.com/IU-Capstone-Project-2024/MoniDorm/assets/95234842/e35328dd-1b79-4b39-bb6c-60a4c92cdc03)

# API (REST Contract)

## ~~Version 1.0~~ (11.06.2024)
[contract-1.0.json](https://github.com/user-attachments/files/15793658/contract-1.0.json)

To the proper usage, upload the file to the next resource: https://editor-next.swagger.io/

## ~~Version 1.1~~ (11.06.2024)
[contract.json](https://github.com/user-attachments/files/15827844/contract.json)

To the proper usage, upload the file to the next resource: https://editor-next.swagger.io/

## ~~Version 1.2~~ (11.06.2024)
[contract.json](https://github.com/user-attachments/files/15838726/contract.json)

To the proper usage, upload the file to the next resource: https://editor-next.swagger.io/

## ~~Version 1.3~~ (21.06.2024)
[contract.json](https://github.com/user-attachments/files/15931157/contract.json)

To the proper usage, upload the file to the next resource: https://editor-next.swagger.io/

## ~~Version 1.4~~ (23.06.2024)
[contract.json](https://github.com/user-attachments/files/15942003/contract.json)

To the proper usage, upload the file to the next resource: https://editor-next.swagger.io/

# Telegram Bot FSA Schema

![bot-dialogue-fsa](https://github.com/IU-Capstone-Project-2024/MoniDorm/assets/60219583/6ae35d34-35a8-4e76-a6e6-1bff7d61e122)

# PostgreSQL Database Schema

![image](https://github.com/IU-Capstone-Project-2024/MoniDorm/assets/60219583/b2e6fd37-a214-426b-8e4f-9ec24de85d74)

# ~~Architecture of notification system~~ (Deprecated since 23.06.2024)

### Relevant properly to the Grafana for now. It seems, that admin panel will have the same flow

![notification_system](https://github.com/IU-Capstone-Project-2024/MoniDorm/assets/95234842/61a31ec7-6056-457f-ab81-a625afa2e3c0)

#### ~~API-SERVER --> telegram bot server:~~ (Deprecated since 23.06.2024)

Notify Request:

```json
{[
  {
    "placement": "...",
    "category": "...",
    "failure_date": "...",
    "description": "..." (optional)
  },
  ...
]}
```
