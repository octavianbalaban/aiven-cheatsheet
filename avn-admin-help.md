% avn-admin help          
account acl show                                                Get Account Acl
account acl update                                              
account auth-methods describe                                   Account Authentication Method Get
account auth-methods errors                                     Get Account Authentication Method Error Logs
account auth-methods link-domain                                
account auth-methods list                                       Get Account Authentication Method List
account auth-methods list-domains                               Get Account Authentication Method Domains
account auth-methods unlink-domain                              
account auth-methods update                                     
account create                                                  Create a new account.
account describe                                                
account list                                                    Get Account List
account project add                                             
account show                                                    Get Account
account team delete                                             Delete a team.
account team describe                                           Show information about a team.
account team migrate-to-group                                   Migrate a team to a user group, copying members, project permissions, and IdP auto-join.
account teams list                                              Get Teams List
account update                                                  
acorn logs                                                      Get Acorn Logs
addresses                                                       List addresses.
addresses create                                                Address Create
addresses delete                                                Address Delete
addresses events                                                Show address event log.
addresses patch                                                 Address Update
aiven-db create-readonly-user                                   
appbuilder block create                                         Block an app.
appbuilder block set                                            
appbuilder config set                                           Set the value of a key in the appbuilder config.
appbuilder cost health                                          Health check for app builder cost modeling.
appbuilder cost stats                                           Generate cost statistics for app builder usage.
appbuilder get                                                  Find an app by its ID and version (optional). Returns all versions by default, ordered by version descending.
appbuilder list                                                 List all AppBuilder apps with optional filters.
appbuilder simulate get                                         Get app simulation and save locally for upload to dev (interactive).
appbuilder simulate insert create                               Execute INSERT statement on dev ClickHouse (DEVELOPMENT ONLY).
appbuilder simulate upload                                      Upload app simulation to dev (interactive: loads from saved simulation file).
appbuilder simulate upload-files create                         Upload generated files and copy assets to dev GCS (DEVELOPMENT ONLY).
appbuilder simulation                                           Get INSERT statement and generated files for simulating an app.
appbuilder unblock create                                       Unblock an app.
appbuilder unblock set                                          
application-user delete                                         
application-user list                                           Application User List
application-user show                                           Application User Show
application-user token delete                                   
archived-nodes get                                              Get Archived Node
audit get-session                                               Download audit session logs.
authz-integrations create                                       Create an Entitle REST API integration that connects to Aiven's rest-admin-authz service.
authz-integrations credentials rotate                           Rotate the access token that an Entitle REST API integration uses to authenticate calls to rest-admin-authz.
billing card describe                                           Describe details for a single credit card.
billing card list                                               List credit cards.
billing charges associate                                       Associate successful Stripe charges and payouts.
billing charges drop                                            Forego a charge.
billing charges list                                            Show charges waiting for approval.
billing commitment create                                       Create a new commitment for an organization.
billing commitment delete                                       Delete billing commitment from an organization.
billing commitment list                                         List all commitments for an organization. Includes commitments set on billing group level.
billing commitment show                                         Return a commitment with name and billing group.
billing commitment update                                       Update the data for an existing commitment for an organization.
billing credit-memos delete                                     Delete a credit note.
billing credit-memos pdf                                        Return an invoice as a PDF.
billing credit-memos send                                       Send a credit memo email.
billing credit-memos show                                       Get a credit memo by ID.
billing credit-memos update                                     Update a credit memo.
billing discount create                                         Create a discount for a root account.
billing discount delete                                         Delete a discount for a root account.
billing discount list                                           List all discounts for a root account.
billing discount update                                         Update a discount for a root account.
billing dunning list-paused-notifications                       Show organizations / billing groups / invoice numbers for which dunning notifications are paused.
billing dunning list-sent-notifications                         Show sent dunning notifications for the provided year and month.
billing dunning list-upcoming-notifications                     Show upcoming dunning notifications for the provided (or current) date.
billing dunning pause-notifications                             Pause dunning notifications. One of organization-id, billing-group-id or invoice-number should be provided.
billing dunning send-notifications                              Send dunning notifications for organization or billing group to provided email addresses.
billing extra-charges                                           Get project extra charges for a set of billing groups, organizations, or a SalesForce account.
billing extra-charges all                                       List all project extra charges.
billing extra-charges create                                    Create a new project extra charge.
billing extra-charges project                                   List project extra charges for the given project.
billing extra-charges update                                    Update project extra charge.
billing group activate                                          Activate all projects within a specific billing group.
billing group describe                                          Show details of one billing group.
billing group event-log                                         Show billing group event log.
billing group migrate                                           Migrate billing group from Aiven direct billing to marketplace billing.
billing group populate-country-code                             Populate empty country_code values with credit_card country_code.
billing group project-assign                                    Assign a project to a billing group.
billing group projects                                          Billing Group List Projects
billing group suspend                                           Suspend all projects within a specific billing group.
billing group update                                            Update billing details of a billing group.
billing group users activate                                    Activate all users within a specific billing group.
billing group users show                                        List users that are members of projects attached to a billing group.
billing group users update                                      Update state of users that are members of projects attached to a billing group.
billing group vat-id                                            Confirmation check for the VAT ID added to a billing group.
billing group verify-addresses                                  Verify billing addresses.
billing groups dunning                                          Return dunning log of pauses affecting the billing group. Meaning, organization and billing group level pause logs are returned.
billing groups patch                                            Updates billing group.
billing invoice csv                                             Return invoice lines of an invoice as a csv.
billing invoice describe                                        Show details of given invoice, including charges.
billing invoice download                                        Save a local copy of a customer invoice.
billing invoice dunning                                         Billing Invoice Get Dunning
billing invoice gcloud-usage-report                             Prepare gcloud usage report.
billing invoice latest                                          Describe the latest invoice of the billing group or project.
billing invoice list                                            List project or billing group invoices.
billing invoice pdf                                             Return an invoice as a PDF.
billing invoice pdf regenerate create                           Billing Invoice Pdf Regenerate
billing invoice reset                                           Update an existing invoice to show the current billing information of its billing group.
billing invoice retry charge                                    Retry charging failed invoice immediately (via biller).
billing metronome customer-contract                             Get the Metronome customer and contract ID for an organization.
billing netsuite export-billing-groups                          Create Netsuite export of billing information for given month.
billing netsuite export-invoices                                Create Netsuite export of invoices for given month.
billing vat missing                                             List EU based projects that are missing a VAT ID.
billing-card delete                                             Delete a billing card.
blocked-cookies activate                                        Mark an existing cookie as actively blocking, providing a note as explanation.
blocked-cookies create                                          Add a blocked cookie.
blocked-cookies deactivate                                      Mark an existing cookie as deactivated (no longer blocking signup/account confirmation).
blocked-cookies list                                            List blocked cookies.
blocked-cookies show                                            Show information of a blocked cookie.
blocked-countries add                                           
blocked-countries delete                                        
blocked-countries list                                          List of country codes that are blocked from signing up.
blocked-countries show                                          Show information of a blocked country.
blocked-countries update                                        
ca-certificates get active                                      
ca-certificates update                                          
ca-certificates validate                                        
ca-status                                                       Check CA certificate status for nodes in a service or all services in a project.
ca-status-internal                                              Generate a summary report of CA certificate status across internal Aiven projects.
cert renew-all                                                  Renew tls_certs entries that are about to expire.
cert request                                                    Request a new Let's Encrypt certificate for the given domain.
clickhouse cluster-status                                       Get Clickhouse Cluster Status
clickhouse diagnose                                             Get diagnostic information about a ClickHouse service.
clickhouse features report                                      Statistics about used features on all ClickHouse services.
clickhouse fleet query                                          Run a read-only SQL query on all powered-on ClickHouse services.
clickhouse kafka-pause-mode set                                 Set Kafka integrations' pause mode for requested service.
clickhouse migrations apply                                     Apply pending migrations for a schema on the associated ClickHouse services.
clickhouse migrations history                                   Run migration history for a schema on the associated ClickHouse services.
clickhouse migrations mark-next-changeset-ran                   Mark the next pending changeset as already executed.
clickhouse migrations schema-names                              List all available ClickHouse migration schemas and their associated services.
clickhouse migrations status                                    Run migration status for a schema on the associated ClickHouse services.
clickhouse migrations task                                      Check the status of a background migration task.
clickhouse read-only-mode set                                   Set read-only mode value for requested service.
clickhouse table-settings reset                                 Reset setting for a given table.
clickhouse table-settings set                                   Set setting for a given table.
cloud access-keys annotate                                      Add or update annotations on a cloud access key.
cloud access-keys export                                        Export compliance report as CSV for PCI-DSS auditors.
cloud access-keys get                                           Get detailed information about a specific cloud access key.
cloud access-keys list                                          List cloud access keys from the database.
cloud access-keys refresh                                       Refresh cloud access keys by querying configured cloud providers.
cloud access-keys report                                        Display a compliance summary report for cloud access keys.
cloud access-keys violations                                    List policy violations for cloud access keys.
cloud akamai image get                                          Get an image by id or label.
cloud akamai image list                                         List all akamai images.
cloud akamai image replicate                                    Replicate an image to all regions except the ones specified.
cloud akamai quota list                                         Show Akamai quotas configured in system config.
cloud akamai quota update                                       
cloud azure compute-gallery setup                               
cloud azure location setup                                      
cloud azure orphaned-images delete                              Delete orphaned azure images (ie: those that do not exist in aivendb) up to a given limit (to avoid timeouts and to allow the delete list to be reviewed more easily).
cloud azure orphaned-network-objects delete                     Delete orphaned IP addresses/interfaces for Azure.
cloud azure peering create                                      
cloud azure peering show                                        
cloud azure peering sync                                        
cloud azure peering update                                      
cloud azure quotas list                                         Show raw Azure quotas.
cloud azure storage delete                                      
cloud azure storage setup                                       
cloud buckets delete                                            Delete a private bucket that failed to create & potentially schedule a new one for re-creation.
cloud buckets get-object-metadata                               Load the metadata of specific keys in the bucket.
cloud buckets list                                              List object storage buckets for a single cloud, or multiple clouds using the same object storage driver.
cloud buckets list-contents                                     List bucket contents.
cloud buckets orphan-sites find                                 Traverse cloud buckets to find orphan storage sites.
cloud buckets orphan-sites list-found                           List orphan storage sites found by previous find operation.
cloud buckets orphan-sites request-deletions                    List orphan storage sites found by previous find operation.
cloud buckets update-storage-driver                             Modify buckets storage driver.
cloud byoc storage create                                       Create new Object Storage.
cloud config list                                               List database cloud-config contents.
cloud config storage update                                     Update database cloud-config backup and/or tiered storage location.
cloud config update                                             Update database cloud-config contents.
cloud delete-unattached-network-interfaces                      Delete unattached network interfaces.
cloud do delete-archived-node                                   This is a temporary command and should be removed.
cloud do-spaces quota list                                      Show DigitalOcean Spaces quotas configured in system config.
cloud do-spaces quota update                                    Update DigitalOcean Spaces quotas configured in system config.
cloud dynamic-disk-sizing pricing list                          Cloud Dynamic Disk Sizing Pricing List
cloud google region setup                                       
cloud ip-addresses delete-unattached                            Delete unattached public IP addresses.
cloud ip-addresses list-public                                  List public IP addresses.
cloud list-neighbors                                            Get all nodes that have neighbors.
cloud list-vms                                                  List VMs in clouds.
cloud list-volumes                                              List volumes in clouds.
cloud nearest-clouds list                                       List nearest clouds to a given origin cloud.
cloud network-interfaces list                                   List network interfaces for given cloud.
cloud network-name update                                       Update a single cloud's network name.
cloud object-storage overrides set                              
cloud object-storage update-storage-type                        Modify the storage_type associated to an existing object storage and its related buckets.
cloud oracle images cloud_name                                  Show custom images stored in this Oracle cloud's account.
cloud oracle quotas region                                      Show raw Oracle quotas.
cloud oracle region setup                                       
cloud ovh s3-user-policy compute                                Compute which S3-policy should be used for the S3-user for the given OVH project.
cloud ovh s3-user-policy get                                    Fetch the S3-user policy attached to the S3-user used by the given OVH project.
cloud ovh s3-user-policy reset                                  Reset the S3 user policy for the S3-user of the provided project to the computed policy.
cloud ovh setup buckets                                         Setup buckets for an OVH project.
cloud ovh setup s3-credentials                                  Setup S3 credentials for storage user in OVH project.
cloud ovh unused-ports delete                                   Delete unused ports in matched clouds.
cloud ovh unused-ports list                                     List unused ports in matched clouds.
cloud ovh unused-server-groups delete                           Delete unused server groups in matched clouds.
cloud ovh unused-server-groups list                             List unused server groups in matched clouds.
cloud ovh user create                                           Create a new OVH user.
cloud ovh user delete                                           Delete OVH user.
cloud ovh user get                                              
cloud ovh user list                                             List OVH users; use --json flag to print assigned roles.
cloud ovh user s3-access-keys delete                            
cloud ovh user s3-access-keys list                              
cloud ovh user swift-access-keys delete                         Delete a Swift EC2 access key. Provide --cred-name or --ovh-project + --ovh-user-id.
cloud ovh user swift-access-keys list                           List Swift EC2 access keys. Provide --cred-name or --ovh-project + --ovh-user-id.
cloud ovhus setup buckets                                       
cloud ovhus setup s3-credentials                                
cloud ovhus setup user-policy                                   
cloud ovhus unused-ports delete                                 Delete unused ports in matched clouds.
cloud ovhus unused-ports list                                   List unused ports in matched clouds.
cloud ovhus unused-server-groups delete                         Delete unused server groups in matched clouds.
cloud ovhus unused-server-groups list                           List unused server groups in matched clouds.
cloud ovhus user create                                         Create a new OVHUS user.
cloud ovhus user delete                                         Delete OVHUS user.
cloud ovhus user get                                            
cloud ovhus user list                                           List OVHUS users; use --json flag to print assigned roles.
cloud ovhus user s3-access-keys delete                          
cloud ovhus user s3-access-keys list                            
cloud pricing list                                              Cloud Plan Pricing List
cloud quota check                                               Check quotas and request increases if necessary.
cloud show                                                      Cloud Get By Name
cloud snapshot delete                                           Delete cloud snapshots. Currently only supports AWS.
cloud static-ip delete                                          Delete a static-ip by reference id.
cloud static-ip list                                            List static IPs for a given cloud.
cloud static-ip migrate                                         
cloud static-ip termination-protection                          Toggle termination protection for a static-ip.
cloud temporary-token create                                    
cloud terminate                                                 Terminate VMs by name.
cloud tiered-storage pricing list                               Cloud Tiered Storage Pricing List
cloud upcloud fix-server-group-assignment                       Assign nodes to server groups, creating them as required.
cloud upcloud orphaned-storage-objects delete                   Delete orphaned upcloud storages (ie: those ending in -import).
cloud upcloud unused-server-groups delete                       Delete unused server groups in matched clouds.
cloud upcloud unused-server-groups list                         List unused server groups in matched clouds.
cloud-credentials access-keys delete-disabled                   Delete disable cloud credential access keys.
cloud-credentials access-keys delete-unused-keys                Permanently delete unused access keys in the cloud (providers without reversible disable).
cloud-credentials access-keys disable-unused                    Disable unused cloud credential access keys (reversible disable only). Confirmation is requested for each credential.
cloud-credentials access-keys enable                            Enable cloud credential access key.
cloud-credentials access-keys list                              List cloud credential access keys.
cloud-credentials access-keys rotate                            Rotate cloud credential access keys.
cloud-credentials annotate                                      Add or update annotations on a cloud credential.
clouds upcloud object-storage instance create                   Create a new object storage instance.
clouds upcloud object-storage user delete                       Delete object storage users.
clouds upcloud object-storage users setup                       Setup object storage users.
cmks access-checks                                              Show results of recent access check for a CMK.
cmks check                                                      Run an access check against a CMK and report detailed results.
cmks lookup                                                     Reverse lookup: find CMKs matching a resource ARN across all projects in an organization.
cmks project accessors                                          Get CMK accessor identities that must be granted access to the customer's KMS key.
cmks project list                                               List CMKs for a project.
cmks project set-default                                        Set a CMK as the project default.
cmks project unset-default                                      Unset a CMK as the project default.
cmks service show                                               Show which CMK a service is using.
cmks show                                                       Show details of a specific CMK and its service associations.
console client-upgrade-notifications create                     Create a Console client upgrade notification.
console client-upgrade-notifications list                       List Console client upgrade notifications.
console disable-upgrade                                         Disable Console production upgrades.
console enable-upgrade                                          Enable Console production upgrades.
console feature-flags disable                                   Disable a feature flag.
console feature-flags enable                                    Enabled a feature flag.
console feature-flags list                                      Retrieve list of feature flags.
console notifications create                                    Create a console notification id.
console notifications list                                      Retrieve notifications list.
containers cleanup                                              
containers list                                                 
credentials akamai-lish create                                  Create and store the SSH private key used for akamai_management credentials to access the LISH Console.
credentials akamai-lish delete                                  Delete the SSH authorized key(s) that akamai_management credentials use to access the LISH Console.
credentials akamai-lish get                                     Show the SSH public keys and profile for akamai_management credentials to access the LISH Console.
credentials history                                             
credentials recover                                             Recover an older version of a credential.
credentials refresh-aws-byoc-credentials                        (Semi-)temporary command for copying main AWS credentials to BYOC specific credentials.
credentials remove                                              Remove existing credential value from aiven-db.
credentials rename-akamai-token                                 Temporary command to change the label of the Linode token underlying a given credential.
credentials set                                                 Create new credential or update the value of an existing one.
credentials set-akamai-details                                  Temporary command for populating missing Akamai credential username, account and token id.
credentials set-aws-details                                     Temporary command for populating missing AWS credential username and account.
credentials set-google-project                                  Temporary command for populating missing Google credential project.
credits assign                                                  Assign unassigned credits to a billing group.
credits batch create                                            Create a batch of credit codes.
credits code                                                    Create a new credit code, optionally assigning to a billing group.
credits compensate-csv                                          CSV file needs to be in the format as follows.
credits compensation                                            Calculate the compensation credits for service outage according to https://aiven.io/sla.
credits describe                                                Describe a credit code.
credits events list                                             List audit log entries for a credit code.
credits list                                                    List credits.
credits promotion create                                        Create a new promotion credit code. These are group codes with a fixed prefix for use in events and in collateral.
credits promotion list                                          List all promotional credit codes.
credits search                                                  Search credits with cursor-based pagination.
credits sla-report-from-compensation                            Reports SLAs based on outage credits given.
credits value update                                            Adjust credit value or expiry time.
custom-cloud bastion-service create                             Create a bastion service in a targeted cloud.
custom-cloud bastion-service move                               Moves and launches a bastion service to the customer cloud.
custom-cloud check-connectivity                                 
custom-cloud check-connectivity                                 Check Conectivity
custom-cloud config create                                      Create an entry in the cloud_config table.
custom-cloud default-gateways create                            Create default 2 gateways as we have in production (intended for dev).
custom-cloud gateway create                                     Create a gateway service in a targeted region.
custom-cloud proxy-user-setup create                            Create a bastion service in a targeted cloud.
custom-cloud support-project create                             Create a special support project for a new BYOA customer.
custom-cloud-environment bastion list                           Get Custom Cloud Environment Bastion List
custom-cloud-environment bastion-service-user rotate-password   Rotate the password of the main service user of each bastion of a custom cloud environment.
custom-cloud-environment cloud list                             Get Custom Cloud Environment Cloud List
custom-cloud-environment cloud set-environment-id               
custom-cloud-environment cloud update                           
custom-cloud-environment cloud update-tags                      Refresh the tags of the nodes in the requested BYOC clouds.
custom-cloud-environment create                                 
custom-cloud-environment delete                                 Delete of a custom cloud environment possibly ignoring its state and
custom-cloud-environment describe                               Describe a single custom cloud environment, including bastion and recent event log entries.
custom-cloud-environment event-log                              Get Custom Cloud Environment Event Log List
custom-cloud-environment generate-object-storage-configs        (Re)generate object storage configs for the BYOC cloud, and optionally use them for any new services.
custom-cloud-environment get                                    Get Custom Cloud Environment Get
custom-cloud-environment list                                   Get Custom Cloud Environment List
custom-cloud-environment permissions get                        Get Custom Cloud Environment Permissions Set
custom-cloud-environment permissions set                        
custom-cloud-environment pricing copy-default-prices-to-clouds  Set prices for all active new style BYOC clouds to the default prices currently defined in database.
custom-cloud-environment provision                              
custom-cloud-environment refresh-dynamic-gateway-config         
custom-cloud-environment refresh-shared-images                  Create an executor task to update set of images shared with customer remote cloud account.
custom-cloud-environment refresh-temporary-storage-credentials  
custom-cloud-environment schedule-deletion                      Schedule deletion of a custom cloud environment.  This will perform the
custom-cloud-environment search                                 Search for a custom cloud environment or environments by any related value.
custom-cloud-environment storage-user aws create                Create new storage credentials for the given AWS IAM user.
custom-cloud-environment terraform-template                     Show the terraform template for a custom cloud environment.
custom-cloud-environment terraform-variables                    Get Custom Cloud Environment Terraform Variables
custom-cloud-environment update                                 
custom-file download                                            Download a custom file.
custom-files list                                               Show list of custom files.
customers search                                                Search for customers by Salesforce account name
customers services search                                       Search for active services by Salesforce account name
data migrations run                                             Run a data migration.
describe                                                        Find project(s) based on associated name or ID, and show summary.
dev entitle terraform-dependencies create                       Setup entitle users for dev environment and generate terraform.tfvars template with their credentials.
dns orphan delete                                               Delete orphan DNS records from DNS providers.
dns record check                                                Check a DNS record by hostname.
dns record list                                                 List all DNS records from the database.
dns record list-from-provider                                   List DNS records for a zone directly from the DNS provider.
dns record rebuild                                              Update/rebuild DNS records for a service or a single hostname.
dns zone list                                                   List available DNS zones.
dns zone-record list                                            List all DNS zone records from the database.
do capacity-workflow                                            Generate DO capacity message, validate issue, and print silence commands for open alerts.
domains                                                         Domain Get
domains delete                                                  
domains delete                                                  Forcibly delete a registered domain.
domains verify create                                           Domain Trigger Verify
email-domains anonymous batch-update                            Update anonymous email domains from text file.
email-domains anonymous list                                    List email domains that are blocked from signing up.
email-domains anonymous show                                    Show information of a blocked email domain.
email-domains reputation abuse-users                            Place all users matching some email domain into the abused state.
email-domains reputation add                                    Add a new entry into the email_domain_reputation table.
email-domains reputation refresh                                Create work item to update cached email domain reputation entry.
email-domains reputation update                                 Update some email domain reputation entry.
emissions calculate                                             Manually run emissions calculation for a specific day.
es tasks list                                                   Command is used to list the tasks on an Elasticsearch cluster.
eversql insights list                                           List performance insights for a given service and database.
eversql optimization get                                        Get information for an optimization based on its id.
eversql optimization list                                       List information about recent optimizations.
eversql project_insights list                                   List performance insights for a given project.
eversql slowlogs list                                           List slow logs.
eversql slowqueries list                                        List slow queries for a given service and database.
executor logs                                                   Get Executor Logs
executor workitem-logs                                          Show executor activity during the most recent workitem relating to the search criteria.
external cloud-providers pricing                                External Cloud Providers Pricing
heartbeats config diagram                                       Render a UML sequence diagram to understand the meaning of the heartbeats-related configuration options.
help                                                            Print list of commands with short help.
image events list                                               Get Event Log
image list-packages                                             
internal-integrations applications create                       
internal-integrations applications list                         
jwk create                                                      Create a new JWK with server-generated keys.
jwk list                                                        List all JWKs, optionally filtered by state.
jwk update                                                      Update the state of a JWK.
kafka acl list                                                  Get Kafka Acls List
kafka busiest-topics                                            Get Busiest Topics
kafka connector-plugins list                                    Get Kafka Connector Plugins
kafka connectors list                                           Get Kafka Connectors
kafka connectors pause                                          Pause a Kafka connector.
kafka connectors restart                                        Restart a Kafka connector.
kafka connectors resume                                         Resume a Kafka connector.
kafka connectors show                                           Get Kafka Connector
kafka connectors status                                         Get Kafka Connector Status
kafka connectors stop                                           Stop a Kafka connector.
kafka connectors tasks restart                                  Restart a Kafka connector task.
kafka consumer-groups list                                      Get Kafka Consumer Groups
kafka consumer-subscriptions list                               Get Kafka Consumer Subscriptions
kafka controller probe-log-end-offsets                          
kafka controller show                                           Show kafka controller details.
kafka controller status                                         Kafka Kraft Status
kafka delete-kafka-cluster-id-from-service-state                Delete kafka_cluster_id from services in batches.
kafka diskless pg bump-plan                                     Upgrades service plan for PG service linked to Kafka Diskless.
kafka download-backup                                           Download backup for a Kafka service.
kafka features audit-logs disable                               Disable Kafka audit logging.
kafka features audit-logs enable                                Enable Kafka audit logging with sensible defaults.
kafka features audit-logs show                                  Show current Kafka audit logging configuration.
kafka features audit-logs update                                Update an existing Kafka audit logging configuration.
kafka flags list                                                Show Kafka flags.
kafka health                                                    Get Kafka Health
kafka kraft add-voter                                           Add a voter to the Kafka KRaft controller.
kafka kraft remove-voter                                        Remove a voter from the Kafka KRaft controller.
kafka kraft status                                              Show KRaft controller status.
kafka leader balance show                                       Show brokers with the most leaders per topic.
kafka metrics list                                              Get Kafka Metrics
kafka mirrormaker replication-flows summary                     Get Kafka Mirrormaker Replication Flows Summary
kafka offsets list                                              Get Kafka Offsets
kafka partition distribution                                    Show kafka partition count and sizes per broker.
kafka partition reassign list                                   Show kafka partition reassignment list.
kafka partition reassign list                                   Show list of ongoing partition reassignments.
kafka placement plan distribute                                 Evenly distribute Kafka placement.
kafka placement plan show                                       Get Kafka Placement Plan Show
kafka schema config list                                        Get Kafka Schema Config
kafka schema config show                                        Get Kafka Schema Config For Subject
kafka schema subjects list                                      Get Kafka Schema Subjects
kafka schema subjects versions list                             Get Kafka Schema Subject Versions
kafka schema subjects versions schema show                      Get Kafka Schema Subject Version Schema
kafka schema-registry acl list                                  Get Schema Registry Acls List
kafka topic leader-distribution                                 Show topic leader distribution across brokers.
kafka topic leader-election                                     Trigger leader election for topics and partitions.
kafka topic show                                                Get Kafka Topic
kafka topic state                                               Show topic state.
kafka topic state-summary                                       Show kafka topic state summary.
kafka topic summary                                             Get Kafka Topics Summary
kafka underreplicated-partitions                                List underreplicated partitions for a broker.
login                                                           Authenticate + cache token locally. Supports Okta OAuth2 and password authentication.
logout                                                          Logout (expires current API token + clears cached token if present).
logs acorn-stats                                                
logs delete                                                     Censor a set of system logs.
logs stats                                                      Statistics for log lines matching grep pattern.
maintenance disabled list                                       Get Disabled Maintenances
maintenance info                                                Get Maintenance Info
maintenance list                                                Get Service Maintenance List
maintenance stats                                               Get maintenance target stats and per services/project/account rollout stats.
marketplace metering fee-breakdown aggregate                    Show fee breakdown for a billing group, aggregated by type of usage and/or service for a month.
marketplace metering fee-breakdown aggregate csv                Show fee breakdown for a billing group, aggregated by type of usage and/or service for a month, as CSV.
marketplace metering fee-breakdown csv                          Download fee breakdown for a billing group for a month, as CSV. Output is limited to 20k records.
marketplace one-time-charge list                                List all marketplace one time charges for a billing group, organization or salesforce account.
meta make command                                               
metacore worker-pools delete                                    Delete a Meta Core worker pool.
metacore worker-pools get                                       Get a specific Meta Core worker pool.
metacore worker-pools list                                      List Meta Core worker pools.
metacore worker-pools multi-tenant upsert                       Upsert a multi-tenant Meta Core worker pool.
metacore worker-pools single-tenant upsert                      Upsert a single-tenant Meta Core worker pool.
mysql download-basebackup                                       Download MySQL basebackup.
mysql download-binlogs                                          Download all binary logs associated with a MySQL basebackup.
mysql query-almond                                              
mysql show-replica-status                                       Run SHOW REPLICA STATUS on master, standby or read replica nodes and print output.
mysql tables list-without-pk                                    Mysql List Tables Without Pk
mysql tables size                                               Get Mysql Tables Size
mysql upgrade-check status                                      Mysql  Upgrade Check Status
node actions show                                               Show actions list for a given node.
node add-volume                                                 Create and attach a new volume to a node. AKA add disk to a node.
node avn-prune consumer-groups                                  Describe Consumer Groups
node avn-prune restart-service                                  
node container-units list                                       List units in a node container.
node container-units show                                       Show detailed information about a unit in a node container.
node datadog-agent status                                       Get Datadog Agent Status
node ips list                                                   Get Node Ips
node is-commit-deployed                                         Check if a specific commit SHA is included in the node's deployed prune version.
node list-neighbors                                             List neighbors for a DO node.
node list-recent                                                List recent nodes by optional IP address, tenant_id and/or timestamp.
node logs container                                             Get Container Logs For Node
node logs system                                                Get Vm Logs For Node
node logs user                                                  Get User Logs For Node
node logs vm                                                    Get Vm Logs For Node
node metrics show                                               Fetches metrics for a single node.
node packages list                                              List all packages installed in a node, either on the host or the container.
node reboot                                                     Reboot a node at the cloud provider level.
node recover rebooted                                           
node recycle                                                    
node sabotage iptables                                          
node shell avn-prune fping                                      Get Shell Prune Fping
node shell avn-prune state                                      Get Shell Prune State
node shell csystemctl list-units                                Get Shell Csystemctl List Units
node shell csystemctl restart                                   
node shell csystemctl status                                    Csystemctl Unit Status
node shell df                                                   Get Shell Df
node shell dmesg                                                Get Shell Dmesg
node shell du                                                   Get Shell Du
node shell ifconfig                                             Get Shell Ifconfig
node shell iotop                                                Get Shell Iotop
node shell ip6tables                                            Get Shell Ip6Tables
node shell iptables                                             Get Shell Iptables
node shell netstat                                              Get Shell Netstat
node shell ping                                                 Get Shell Ping
node shell ps                                                   Get Shell Ps
node shell robjecter config finder-cutoff                       Set the cutoff for the robjecter finder and restart robjecter service to sync source & destination(s)
node shell robjecter send-notification                          Send a notification to robjecter.
node shell sysctl                                               Get Shell Sysctl
node shell systemctl list-units                                 Migrated since: 2024-09-24 Alternative command: node units list
node shell systemctl restart                                    
node shell systemctl status                                     Systemctl Unit Status
node shell top                                                  Get Shell Top
node show                                                       Show general information for a given node.
node ssh authorize                                              
node type show                                                  Get Node Type Info
node units list                                                 List node vm system units
node units show                                                 Show node vm system unit properties
node update                                                     Update the record of node in the database.
node update-tags                                                Update resource tags for a node.
node volume add                                                 Create and attach a new volume to a node. AKA add disk to a node.
node volume recover-faulted                                     Attempt a recovery of a faulted volume on a node.
node-types                                                      List available node types for a set of cloud drivers. ⚠️ Experimental API endpoint. Subject to change without notice ⚠️.
nodes authorized-keys-changed                                   
nodes list                                                      List Nodes
nodes reset-ping                                                Reset node ping for all nodes in a cloud.
object-storage usage                                            Query services for object storage usage stats.
object-storage-janitor reset-job                                Reset deletion_state of pending_object_storage_object_deletion to pending,
object-storage-janitor reset-job-many                           Reset deletion_state of pending_object_storage_object_deletion to pending or the specified state.
ombud logs                                                      Get Ombud Logs
ombud service-check-circuit-breaker-bypass show                 
ombud service-check-circuit-breaker-bypass update               
opensearch acl list                                             Get Es Acl List
opensearch health                                               Get Es Health
opensearch index list                                           Get Es Index List
opensearch index show                                           Get Es Index Info
opensearch security action-groups                               List all security action groups for an OpenSearch service.
opensearch security config                                      Show security configuration for an OpenSearch service.
opensearch security roles get                                   Get detailed information about a specific OpenSearch security role.
opensearch security roles list                                  List all security roles for an OpenSearch service.
opensearch security roles-mapping                               List all security role mappings for an OpenSearch service.
opensearch security users list                                  Get Security Users
opensearch settings show                                        Show cluster settings for an OpenSearch service.
opensearch shards list                                          List all shards for an OpenSearch service.
opensearch snapshot list                                        Get Es Snapshot List
opensearch tasks list                                           Command is used to list the tasks on an Elasticsearch cluster.
opensearch tasks list                                           Get Es Tasks List
opensearch threadpools list                                     Get Es Threadpools
opensearch update status                                        
organization audit-log list                                     List organization events from the audit_logs table.
organization billing-group list                                 List Organization Billing Groups
organization delete                                             Organization delete CLI command.
organization describe                                           Organization Get
organization event-log list                                     List organization events from the legacy organization_event_log table.
organization groups delete                                      
organization groups describe                                    Get user group associated to the organization.
organization groups list                                        List user groups belonging to the specified organization.
organization groups member-list                                 List all members in a specific user group within an organization.
organization ip-allowlist allow                                 Set the IP allowlist for an org, and enable enforcement.
organization ip-allowlist clear                                 Clear the IP allowlist enforcement flag for an organization.
organization list                                               Organizations List For User
organization permissions list                                   Lists permissions for a specific resource within an organization.
organization permissions remove                                 Remove permissions for a specified princiapl on a resource within an organization.
organization permissions set                                    Set permissions for a specified principal on a resource within an organization.
organization permissions show                                   Show permissions for a specified princiapl on a resource within an organization.
organization project list                                       List Organization Projects
organization service list                                       List services under an organization, ordered by service_id ascending, with cursor pagination.
organization super-admin add                                    Set organization user super-admin status.
organization super-admin remove                                 Remove organization user super-admin status.
organization trial update                                       Update trial for an organization.
organization unit delete                                        
organization unit describe                                      Organization Unit Get
organization unit list                                          List Organization Units
organization unit project list                                  Organization Units With Projects List For User
organization users list                                         Organization Users List
organization vpc list                                           List VPCs for one organization.
organizations dunning                                           Return dunning pause log for the organization. Does not return information about subresources.
partner-alert resolve                                           Resolve a partner alert.
payment-method bank-transfers create                            Create a bank transfer payment method for an organization.
payment-method bank-transfers list                              Payment Method Bank Transfer List
payment-method bank-transfers update                            Update a bank transfer payment method.
payment-method credit-card backfill missing-fingerprints        Backfill missing fingerprints on credit card payment methods by fetching them from Stripe.
payment-method credit-card update                               Update credit card info in the organization.
payment-method custom create                                    Create a custom payment method for an organization.
payment-method custom update                                    Update a custom payment method for an organization.
payment-method delete                                           Delete a payment method from an organization.
payment-method describe                                         Get payment method info.
permissions                                                     Get Permission Matrix
pg databases                                                    Get Pg Databases
pg extensions                                                   Get Pg Extensions
pg patroni api                                                  Execute a raw Patroni API request.
pg patroni history                                              Display Patroni cluster history similar to patronictl history.
pg patroni topology                                             Display Patroni cluster topology similar to patronictl topology.
pg pool create                                                  
pg pool list                                                    List Pg Pools
pg pool update size                                             
pg pool-info                                                    List PGBouncer connection pools with configuration and runtime statistics.
pg query-almond                                                 
pg query-stats reset                                            
pg query-stats show                                             
pg query-stats show-wal                                         Show queries producing the most write-ahead log.
pg replication-slots                                            Get Pg Replication Slots
pg rotate-service-user-credentials                              Rotates the service user password of a service (including replicas) [experimental].
pg upgrade                                                      Perform a full PostgreSQL major version upgrade workflow.
pg upgrade-check start                                          
pg upgrade-check status                                         Pg  Upgrade Check Status
pg verify-wal                                                   Verify that a service can restore from the latest backup.
pgbouncer clients list                                          Get Pgbouncer Clients
pgbouncer pools list                                            List PGBouncer connection pools with configuration and runtime statistics.
pkg mass-upgrade                                                Upgrade to a package on all nodes which have an older version of that package installed.
plan describe                                                   Describe a single service plan.
plan describe-for-service                                       Describe the plan of the given service.
plan migrate-source                                             
plan node-types get                                             Get node_type and preferred_extra_node_types for a plan.
plan node-types update                                          Update node_type and/or preferred_extra_node_types for a plan.
privatelink-inbound build                                       Trigger a build on an inbound privatelink.
privatelink-inbound create                                      Declare an inbound privatelink.
privatelink-inbound delete                                      Delete an inbound privatelink.
privatelink-inbound list                                        List inbound privatelinks.
pro-platform contract create                                    Create a pro platform contract.
pro-platform contract delete                                    Delete a pro platform contract.
pro-platform contract show                                      Retrieve a Pro Platform contract.
pro-platform contract update                                    Update a pro platform contract.
prod disable-upgrade add                                        Disable production upgrades. AKA prod release blocker.
prod disable-upgrade clear                                      Enable production upgrade again. AKA prod release blocker cleared.
prod disable-upgrade set                                        
prod disable-upgrade status                                     Check the status of disable upgrade for prod and console. AKA release blocker status.
prod disable-upgrade update                                     Update the most recent production upgrade blocker.
prod incident end                                               Deprecated in favor of Slack or incident.io.
prod incident set-ongoing                                       Deprecated in favor of Slack or incident.io.
prod is-commit-deployed                                         
prod logs user                                                  Get All User Logs
prod static-ip pool                                             Prod Static Ip Pool For Service
project acl cleanup                                             Analyze ACL cleanup, then persist when there are changes (``typer.confirm`` unless ``--yes``).
project acl cleanup-batch                                       Iterate batches and cleanup project ACLs (``typer.confirm`` once unless ``--yes``; requests persist).
project acl cleanup-show                                        Read-only ACL cleanup analysis (``GET`` only; does not persist).
project acl delete                                              Remove ACL entries from the project.
project acl inventory                                           List ACL literal counts across projects (read-only; paginates and merges per (scope, entry)).
project acl show                                                Show configured ACL for project.
project acl update                                              Update configured ACL for project.
project aws-iam-user create                                     Create project AWS IAM User.
project aws-iam-user show                                       Show configured AWS IAM user for the project.
project ca rotation show                                        Get CA rotation status for a project.
project ca rotation start                                       Start CA rotation for projects matching criteria.
project certificate create                                      Generate a new project certificate.
project certificate expiring                                    List project certificates that are expiring within a given interval.
project certificate update                                      Update certificate activation status.
project custom-plans add                                        Add access to a new custom plan.
project custom-plans list                                       List custom plans for a project.
project custom-plans remove                                     Remove access to a custom plan.
project delete                                                  Delete a project.
project deleted list                                            List Deleted Projects
project deleted revive                                          Revive a deleted project, automatically recreating certificates if needed.
project deleted show                                            Get Deleted Project
project effective-acl evaluate                                  Check if the given ACL is allowed based on  the project's effective ACLs.
project effective-acl show                                      Show effective ACL for project, as used for project related ACL checks.
project maintenance-window disable                              
project maintenance-window reenable                             
project members list                                            List all members of a project.
project metadata show                                           Project Metadata Get
project metadata update                                         
project move                                                    
project node-quota reset                                        Reset project node-quota.
project node-quota set                                          Set project node-quota.
project node-quota show                                         Describe the current node quotas and usage for the given project.
project node-quota show                                         Show project node-quota.
project object-storage-deletion show                            
project search                                                  Find one or more projects by name or ID of the project or some associated object (user, service etc.).
project service-integrations list                               List all the integration endpoints for a project.
project service-integrations show                               Get info about a specific integration endpoint for a project.
project services list                                           List services under a given project.
project services list-backup-deletion-disabled                  List services which have backup deletion disabled in a project.
project services list-deleted                                   List deleted service by name under a given project.
project show                                                    Show general information for a given project.
project show-secrets                                            List secrets for a given project by secret type, but without the secret value.
project summary                                                 Show summary of a project with associated resources.
project webhook test                                            Trigger a test webhook notification for the project tenant.
prune-feature-flags activate                                    Activate/Deactivate flag with delayed activation option.
prune-feature-flags list                                        List feature flags.
public-api report endpoint-performance                          Generate a report for the overall performance of the public API endpoints.
redis info                                                      Redis Info
redis memory doctor                                             Redis Memory Doctor
regatta acls check create                                       Evaluate a single ACL check against an entity's effective ACL.
regatta data-migrations run                                     Run a data migration.
regatta organizations                                           Search for organizations. Returns maximum 1000 organizations. Queries organizations from BigQuery.
regatta projects acls                                           Returns ACL breakdown for a project. ⚠️ Experimental API endpoint. Subject to change without notice ⚠️.
replication incremental-snapshot                                
replication list-available                                      List available universal replication configuration names.
replication remove                                              Replication CLI command to remove the active configuration.
replication setup                                               Replication CLI command to setup the configuration.
replication update                                              Replication CLI command to update according to the current configuration.
security bastion-service-user add-password                      Add a new password for the main service user of each bastion of a custom cloud configuration.
security bastion-service-user flush-old-passwords               Remove all but the newest password from the main service user of each bastion of a custom cloud configuration.
security encryption-key rotate                                  Rotate an encryption key.
security gateway-service-user rotate-password                   Rotate the password of the main service user of a proxy gateway service.
security service-token check                                    Checks if a service token is valid.
service alerts list                                             Get Service Alerts
service almond kafka-schema subjects versions show              Get Kafka Schema Subject Version
service almond status                                           Get Status
service anti-affinity-groups reset                              Reset anti-affinity groups for a service.
service application lifecycle                                   Re-trigger an application service lifecycle operation.
service autoscaler sync-rules                                   
service backups fill-in-from-service-state                      Update service_backups for the given service from its service_state.
service command history                                         Get the cli and admin api command history of a given service.
service config show                                             Get Service Config
service config update                                           Update service config.
service connection-info show                                    Return non-sensitive connection information for a service.
service controlled-switchover cancel                            Reset the controlled switchover state to disable the feature for the ongoing genbump.
service controlled-switchover show                              Show the controlled switchover state.
service debug-info list                                         Show debug info dumps for service.
service debug-info preserve                                     Create a debug info dump for a service.
service debug-info retrieve                                     Retrieve a debug info and decrypt into --out-dir.
service describe                                                
service escalation timeline                                     Retrieve timeline of actions taken against a service during an escalation.
service escalations list                                        Get Service Escalations
service event-log list                                          Get event log for a specific service.
service exclude-eol                                             
service fork                                                    Create a copy of an existing service.
service fping                                                   Ping all nodes within the service using fping over SSH.
service integrations create                                     Create a service integration between two services.
service integrations delete                                     Delete a service integration by ID.
service integrations list                                       Get Service Integration
service log-level delete                                        Unset any log level configuration for a specific unit in a service.
service log-level show                                          Get log level configuration for a service.
service log-level update                                        Update log level for a specific unit in a service.
service logs system                                             Get System Logs For Service
service logs user                                               Get User Logs For Service
service maintenance-window show                                 
service maintenance-window update                               
service metrics show                                            
service node-actions list                                       Get Service Node Actions
service node-monitor                                            Live-updating dashboard for monitoring service nodes.
service nodes list                                              Get Service Nodes
service notes create                                            Add a note to a service.
service notes delete                                            Delete a note from a service.
service notes list                                              Get Service Notes
service object-storage-deletion show                            
service pending-maintenance show                                Get Pending Service Maintenance
service poweroff                                                Poweroff a service.
service poweron                                                 Poweron a service.
service privatelink get                                         Get Privatelink For Service
service prune-feature-flags list                                Retrieve a list of enabled prune-feature-flags for a given service.
service recycle                                                 Bump service generation.
service request-backup                                          Request a backup for a service.
service revive                                                  Revive a deleted service.
service schedule-recycle                                        
service service-state show                                      Get Service State
service show                                                    Get Service
service storage-bucket show                                     Get Service Storage Bucket
service storage-config show                                     Service Storage Config Get
service support-contract show                                   Get Service Support Contract
service tags delete                                             
service tags list                                               List all resource tags of an Aiven service.
service tags set                                                
service termination-protection update                           
service tiered-storage config show                              Service Tiered Storage Config Get
service tiered-storage config update                            Update tiered storage configuration for a service.
service tiered-storage-name update                              
service transcript                                              Get Service Transcript
service update-generation                                       Request a generation update for a service.
service user-alerts list                                        Get Service User Alerts
service user-config show                                        Get Service User Config
service user-config update                                      Update service user config.
service volume add                                              
service-type release                                            
service-type release capability add                             
service-type release capability remove                          
service-type release list                                       
service-type release-from-ci                                    
service-type revert-to-monolith                                 
service-type version-pin clear                                  
service-type version-pin get                                    Show the status of version pins for a service type, including current version and locks.
service-type version-pin lock                                   Lock service type version pin. AKA prod release blocker for an independently deployed service type.
service-type version-pin set                                    
service-type version-pin unlock                                 Enable production upgrade again. AKA prod release blocker cleared.
service-type version-pin update-lock                            Lock service type version pin. AKA prod release blocker for an independently deployed service type.
service-types releases                                          Releases List
services secure-config migrate                                  Migrate service_config to secure_service_config.
stats backup                                                    Fetch object storage backup statistics for a service.
storage-credentials allocate                                    Allocate storage credentials to be used by organizations customer owned storage.
storage-credentials assign                                      Manually assign a storage credential to an organization.
storage-credentials list                                        List storage credentials allocated and/or assigned to organizations.
support contract v3 create                                      
support contract v3 delete                                      
support contract v3 list                                        List support contracts.
support contract v3 show                                        Show details about a support contract.
support contract v3 update                                      
support escalation-number create                                Creates a Twilio escalation phone number.
support escalation-number delete                                Deletes a Twilio escalation phone number.
support escalation-number pricing                               Retrieves Twilio escalation phone number prices.
support escalation-number test                                  Initiates a call to test a Twilio escalation phone number.
system check-version                                            Check local version matches version deployed in production.
system config show                                              Get System Config
system name                                                     Get System Name
system service-types                                            Get Service Types
system version                                                  Get currently deployed production version.
thanos bucket inspect                                           Inspect all blocks in the bucket in detail.
thanos bucket ls                                                List all blocks in the bucket.
thanos health                                                   Query for the health of a thanos cluster.
thanos query                                                    Issue an instant query against a thanos query cluster.
thanos tsdb                                                     Query for the tsdb stats of a thanos cluster.
upgrade-pipeline steps                                          Returns step configuration and the most recent validation.
upgrade-pipeline steps create                                   Create a new upgrade step and seed the initial validation.
upgrade-pipeline steps delete                                   Delete an upgrade pipeline step.
upgrade-pipeline steps update                                   Update an upgrade pipeline step.
upgrade-pipeline steps validate                                 Create a validation for an upgrade pipeline step.
user acl show                                                   User Acl Show
user acl update                                                 
user create                                                     
user delete                                                     
user email list                                                 List emails sent to a user. WARNING: output might not be accurate, use list-slow instead to guarantee that.
user email list-slow                                            List emails sent to a user.
user email regenerate-confirmation                              Regenerate and send email confirmation for user.
user email resend                                               Resend email verification email.
user email test                                                 Send user a test email.
user email-subscription list                                    Email Subscriptions
user email-subscription subscribe                               
user email-subscription subscribe-all                           
user email-subscription unsubscribe                             
user email-subscription unsubscribe-all                         
user list                                                       User List
user me 2fa update                                              Update 2FA for the current user.
user me logout                                                  Logout (expires current API token + clears cached token if present).
user me password update                                         Update current user's password.
user me show                                                    Get Current User
user metadata update                                            
user search                                                     Search for a user by email or pattern.
user search cookie                                              User Show From Cookie
user search ip                                                  User Show From Ip
user search signup-email                                        User Show From Signup Email
user search token                                               Search for users by API token prefix (first 12 characters of token).
user search token                                               Search for users by API token prefix.
user show                                                       User Show
user state notes get                                            Get User State Notes By Id
user state notes list                                           Get User State Notes
user update-signup-country                                      Update a user's signup country (metadata.signup_isocountry).
users acl patch                                                 User Acl Update
users email-subscriptions create                                Subscribes a user to all categories.
users email-subscriptions delete                                Unsubscribes a user from all categories.
users me token refresh create                                   Issues a new api token and revokes the existing token.
users state update                                              Update the state of the user, skipping if the user is already in that state.
vector config show                                              Show currently applied vector config.
vpc build                                                       Create a VPC build work item for the given VPC (either a project VPC or an organization VPC).
vpc insert                                                      Insert a project vpc that was created outside of aiven management plane (e.g. terraform).
vpc list                                                        List VPCs for one project.
vpc peer-requested-connection import                            
vpc peer-requested-connection list                              List peering connection resources requested by a peer account, pending acceptance and not present in aiven-db.
vpc peering connection delete                                   Delete a VPC peering connection (or a transit gateway attachment).
vpc peering connection list                                     List VPC peering connection details.
vpc show                                                        Describe a single VPC and its peering connections.
vpn activate                                                    Activate a region specific vpn connection.
vpn deactivate                                                  Deactivate a region specific vpn connection.
vpn register                                                    Register a new vpn connection.
vpn reregister                                                  Re-register an existing vpn connection.
