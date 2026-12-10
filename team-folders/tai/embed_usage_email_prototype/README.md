# Embed usage monitoring: show embed user email (prototype)

Prototype for showing the embed user's email in Embedded Analytics > Usage monitoring > "Detail User Activities".

- Real source: holistics/data-sg, branch chien-nq-dev, `prod_replica/⛔ usage_monitoring_feature/`.
- The product writes `embed_user_email` from the embed payload into `external_users.email`
  (feature toggle `embed_portal:persist_embed_user_info`, on by default since Dec 2025).
- data-testing4 cannot reach `prod_replica`, so the `public_*` models here are mock query models on `demodb`
  with the same names and columns as the data-sg models. The dataset and dashboard are copies of the data-sg
  ones plus the email change, so the diff can be copied to data-sg.

Change to port to data-sg:
1. `public_external_users.model.aml`: add `dimension email`.
2. `detailed_activities.page.aml`: add an "Embed user email" column to the table and an "Embed user email" filter.
