# Deployment screenshots

Historical evidence from the hands-on AWS EKS deployment on December 6, 2026. Cropped to omit browser chrome, account details, endpoints and sensitive records. These images document a lab, not current service availability.

[Back to project README](../../README.md)

## Terraform workflow

Successful Terraform validation, plan and apply.

![Terraform workflow](01-terraform-workflow.jpg)

## Amazon EKS

Cluster listed as Active.

![Amazon EKS](02-eks-cluster.jpg)

## Amazon RDS

MySQL database listed as Available.

![Amazon RDS](03-rds-database.jpg)

## Application CI

Successful manually triggered application workflow.

![Application CI](04-application-ci.jpg)

## Argo CD

20 healthy and synced applications in the dashboard.

![Argo CD](05-argocd-applications.jpg)

## Storefront

Original starter application running after deployment.

![Storefront](06-storefront.jpg)

## Category service

Fashion frontend page.

![Category service](07-fashion-service.jpg)

## Cart

Product added to the shopping cart; no checkout details shown.

![Cart](08-shopping-cart.jpg)

## Grafana

Node Exporter CPU, memory, network and disk dashboard; host identifiers cropped out.

![Grafana](09-grafana-monitoring.jpg)

## Kibana

Discover histogram and indexed event count; raw log contents excluded.

![Kibana](10-kibana-logging.jpg)
