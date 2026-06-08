# 18 Container Registry

## Overview
Ansible project for 18 Container Registry.

## Structure
```
18-container-registry/
├── roles/
│   ├── 01precheck/
│   │   └── tasks/
│   │       ├── main.yml
│   │       └── tasks.yml
│   ├── 02implementation/
│   │   └── tasks/
│   │       ├── main.yml
│   │       └── tasks.yml
│   └── 03postcheck/
│       └── tasks/
│           ├── main.yml
│           └── tasks.yml
├── project.yml
└── README.md
```

## Usage
```bash
ansible-playbook project.yml -i inventory
```

## Roles
| Role | Description |
|------|-------------|
| 01precheck | Verify prerequisites and connectivity before execution |
| 02implementation | Main implementation tasks |
| 03postcheck | Validate successful implementation |
