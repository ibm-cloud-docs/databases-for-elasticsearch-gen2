---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: databases-for-elasticsearch release notes

subcollection: databases-for-elasticsearch-gen2

content-type: release-note

---

{{site.data.keyword.attribute-definition-list}}

# Release notes
{: #elasticsearch-relnotes}

Use these release notes to learn about the latest updates to {{site.data.keyword.databases-for-elasticsearch_full}} that are grouped by _date_ or _build number_.
{: shortdesc}

## 17 December 2026
{: #databases-for-elasticsearch-gen2-17dec2026}
{: release-note}

Configurable backup retention duration now available
:  You can now configure how long independent backups are kept before they expire on {{site.data.keyword.databases-for-elasticsearch}} Gen 2. The default retention duration is 30 days, and you can set it from 7 to 60 days in the provisioning parameters of your database instance by using the CLI, API, or Terraform. The new setting applies only to backups that are created after the change. For more information, see [Configuring the database instance for independent backups](/docs/cloud-databases-gen2?topic=cloud-databases-gen2-independent-backups&interface=cli#configuring-instance).

## 10 December 2026
{: #databases-for-elasticsearch-gen2-10dec2026}
{: release-note}

More regions available for {{site.data.keyword.databases-for-elasticsearch}} Gen 1 to Gen 2 migration
:  Migration from Gen 1 (Classic) to Gen 2 (VPC) is now available in the Sydney (`au-syd`), Osaka (`jp-osa`), Tokyo (`jp-tok`), Toronto (`ca-tor`), Madrid (`eu-es`), and London (`eu-gb`) regions, in addition to Washington (`us-east`), Dallas (`us-south`), and São Paulo (`br-sao`), for {{site.data.keyword.databases-for-elasticsearch}}. For more information, see [Migrating {{site.data.keyword.databases-for-elasticsearch}} from Gen 1 to Gen 2](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-migrating-elasticsearch-gen1-to-gen2&interface=ui).

## 5 November 2026
{: #databases-for-elasticsearch-gen2-05nov2026}
{: release-note}

New regions available for {{site.data.keyword.databases-for-elasticsearch}} Gen 1 to Gen 2 migration
:  Migration from Gen 1 (Classic) to Gen 2 (VPC) is now available in the `br-sao` and `us-south` regions, in addition to `us-east`, for {{site.data.keyword.databases-for-elasticsearch}}.

## 2 November 2026
{: #databases-for-elasticsearch-gen2-02nov2026}
{: release-note}

{{site.data.keyword.databases-for-elasticsearch}} Gen 1 to Gen 2 migration is now generally available
:  Migration from Gen 1 (Classic) to Gen 2 (VPC) is now available for {{site.data.keyword.databases-for-elasticsearch}}. You can migrate by using the Migration Hub in the {{site.data.keyword.cloud}} console, Terraform, the API, or the CLI. Backup and restore is the supported migration path, and migration supports both Platinum-to-Enterprise and Enterprise-to-Standard plan transitions. For more information, see [Migrating {{site.data.keyword.databases-for-elasticsearch}} from Gen 1 to Gen 2](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-migrating-elasticsearch-gen1-to-gen2&interface=ui).

## 12 October 2026
{: #databases-for-elasticsearch-gen2-12oct2026}
{: release-note}

Context-based restrictions (CBR) support now available
:  You can now use context-based restrictions (CBR) to restrict access to {{site.data.keyword.databases-for-elasticsearch}} resources based on network context, such as IP addresses, VPCs, and {{site.data.keyword.cloud}} services. For more information, see [Managing access with context-based restrictions](/docs//databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-cbr&interface=ui).

## 7 October 2026
{: #databases-for-elasticsearch-gen2-07oct2026}
{: release-note}

Enhanced Bring Your Own Key (BYOK) experience in the provisioning UI
 : The provisioning experience now includes an updated encryption configuration component for customer-managed encryption keys through {{site.data.keyword.keymanagementservicefull}}. This update provides a more consistent key management experience during deployment creation. Learn more about [{{site.data.keyword.keymanagementserviceshort}} integration](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-key-protect&interface=ui) or provision a new [{{site.data.keyword.databases-for-elasticsearch}} Gen 2 deployment](https://cloud.ibm.com/databases/databases-for-elasticsearch/create) with customer-managed encryption enabled.

## 1 October 2026
{: #databases-for-elasticsearch-gen2-01oct2026}
{: release-note}

{{site.data.keyword.databases-for-elasticsearch}} Standard Plan is now available
:  The {{site.data.keyword.databases-for-elasticsearch}} Standard Plan offers the core functionalities of the Elasticsearch service available under an Elastic Basic license. For more information, see [Plan overview](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-elastic-offerings&interface=ui).

## 30 Sep 2026
{: #databases-for-elasticsearch-gen2-30sep2026}
{: release-note}

{{site.data.keyword.databases-for-elasticsearch}} Gen 2 is now available in all VPC multizone regions
:  You can now deploy {{site.data.keyword.databases-for-elasticsearch}} Enterprise in all supported {{site.data.keyword.cloud}} VPC multizone regions (MZRs). This release adds support for Toronto (ca-tor), Tokyo (jp-tok), Osaka (jp-osa), and Sao Paulo (br-sao). For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-overview-gen1-gen2#feature-differentiators).

## 17 September 2026
{: #databases-for-elasticsearch-gen2-17sep2026}
{: release-note}

{{site.data.keyword.databases-for-elasticsearch}} Gen 2 is now available in Dallas and London
:  The {{site.data.keyword.databases-for-elasticsearch}} Enterprise plan is now available in Dallas (us-south) and London (eu-gb). These regions are in addition to the existing regions Montreal (ca-mon), Chennai - Airtel (in-che), Mumbai (in-mum), Frankfurt (eu-de), Washington (us-east), Madrid (eu-es), and Sydney (au-syd).
:  For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-overview-gen1-gen2#feature-differentiators).


## 10 September 2026
{: #databases-for-elasticsearch-gen2-10sep2026}
{: release-note}

{{site.data.keyword.databases-for-elasticsearch}} Gen 2 is now available in multiple regions
:  The {{site.data.keyword.databases-for-elasticsearch}} Enterprise plan is now available in Madrid (eu-es) and Sydney (au-syd), in addition to the existing regions Montreal (ca-mon), Chennai - Airtel (in-che), Mumbai (in-mum), Frankfurt (eu-de), and Washington (us-east). For more information, see [Overview of Gen 1 and Gen 2](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-overview-gen1-gen2#feature-differentiators).



## 6 July 2026
{: #databases-for-elasticsearch-gen2-06jul2026}
{: release-note}

{{site.data.keyword.databases-for-elasticsearch}} Gen 2 is now generally available (GA)
:  {{site.data.keyword.databases-for-elasticsearch}} Gen 2 is now available, offering enhanced performance, improved scalability, and better resource isolation. To find out more, see [Plan overview](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-elastic-offerings&interface=ui) and [Overview of Gen 1 (Classic) and Gen 2 (VPC)](/docs/databases-for-elasticsearch-gen2?topic=databases-for-elasticsearch-gen2-overview-gen1-gen2&interface=ui).
