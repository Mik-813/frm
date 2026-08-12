# FRM - Fitness routine manager

![alt text](image.png)


[▶️ Open Fitness routine manager (FRM)](https://fitness.mik-dev.live)

**Fitness routine manager (FRM)** is an open-source web application that helps you with your bodybuilding journey by:
- Letting you save your custom products and their parameters
- Letting you define, what those parameters are
- Giving you 1500 animated excersizes for free, thanks to [ExerciseDB API v1](https://exercisedb.dev/)
- Tracking your progress and personal records
- Providing an intuitive, modern UI/UX

Going to the gym and having to manually calculate consumed calories and track your progress is burdensome. If only there were a tool that drastically simplified this process without limiting you.

There are popular options out there, each with their own flaws. Some don't allow you to save custom data about the products you consume. Some require a subscription. Others are just hard to use, due to problematic UX.


## Maintenance
Requirements:
- OS shell scripts support
- [Nix](https://nixos.org/download/) installed
- [Docker](https://docs.docker.com/engine/install/ubuntu/) installed

in order to clone this repo with submodules, use
```bash
git clone --recurse-submodules 
```

> **NOTE:**  the repo doesn't contain `exercisedb-api` submodule, due to AscendAPI's request

To see available scripts, execute: 
```
./runner help
```

### Development
Modify `.env.dev` to suit your needs. Then run:
```bash
./runner dev
```

### Production
Create `.env.prod` file and fill it. Then run:

```bash
./runner prod
```
