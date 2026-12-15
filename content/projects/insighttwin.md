+++
title = "InsightTwin: Wastewater Monitoring & CitizenFlood"
description = "InsightTwin, the Monash water platform: CitizenFlood Android water reporting, a wastewater monitoring dashboard, and Jien Weng’s research work in Malaysia."
template = "project-detail.html"
updated = 2026-12-15
aliases = ["/projects/monash-water/"]
[extra]
project_id = "insighttwin"
search_topics = ["InsightTwin", "wastewater monitoring", "CitizenFlood Android app", "water observations", "operator dashboard", "Monash University Malaysia", "wastewater treatment plant research"]
toc = true
+++

## Research and platform

From Dec 2025 to Nov 2026, as a research assistant at Monash University Malaysia, I developed wastewater prediction models using RNNs, Transformers, and Markov chain methods. [InsightTwin](https://insighttwin.page/) connects that work with CitizenFlood field reporting and an operator dashboard. It is live at insighttwin.page, with sign-in, an Android app and a user manual.

CitizenFlood collects community observations on Android. The dashboard supports monitoring and illustrative scenarios. Reports, laboratory readings, and model outputs retain separate meanings.

## CitizenFlood Android app for water observations

{{ phone(src="/img/projects/insighttwin/citizenflood-1.1.0.webp", alt="CitizenFlood 1.1.0 map with the report menu open: flooding, rain, water appearance and add measurement", width=720, height=1600, caption="CitizenFlood 1.1.0 · report menu on the map") }}

CitizenFlood lets people record what they see from an Android phone: flooding, rain, water appearance, and measurements. Reports sit on a map next to the nearby treatment plants, and each person can review their own reports.

Version 1.1.0 shares one account and one service with the website, so a report made on the phone shows up on the platform. The [Android download page](https://insighttwin.page/download) provides the APK directly, with no Play Store needed. Community reports are observations; they should be interpreted separately from laboratory measurements.

{{ figure(src="/img/projects/insighttwin/download.webp", mobile_src="/img/projects/insighttwin/download-mobile.webp", mobile_width=780, mobile_height=1280, alt="InsightTwin download page for the CitizenFlood Android app, version 1.1.0", width=1280, height=853, caption="insighttwin.page/download · CitizenFlood 1.1.0 direct APK") }}

## Wastewater treatment plant operator dashboard

The [operator dashboard](https://insighttwin.page/dashboard) maps the monitored treatment plants around the Klang Valley, with a plant search, a community-report layer, and a simulation lab for scenario exploration. Laboratory readings, community observations, and illustrative model outputs have different meanings and keep their source context. Scenario outputs are illustrative rather than validated predictions.

{{ figure(src="/img/projects/insighttwin/dashboard.webp", mobile_src="/img/projects/insighttwin/dashboard-mobile.webp", mobile_width=780, mobile_height=1280, alt="InsightTwin water monitoring dashboard: map of the Klang Valley with the NXP and Petaling-Mawar treatment plants", width=1280, height=853, caption="Operator dashboard · plant map, search and community reports") }}

## Documentation

The [user manual](https://docs.insighttwin.page/) covers getting started for citizens and operators, reporting and monitoring workflows, model methods, and release procedures.

{{ figure(src="/img/projects/insighttwin/docs.webp", mobile_src="/img/projects/insighttwin/docs-mobile.webp", mobile_width=780, mobile_height=1280, alt="InsightTwin documentation site home page with guides for citizens and operators", width=1280, height=853, caption="docs.insighttwin.page · user manual") }}

## Wastewater research, publications, and experience

For my role and broader work, see my [CV](@/cv/_index.md) and [research publications](@/publications/_index.md).
