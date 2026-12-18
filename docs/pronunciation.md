# Pronunciation rules

Both voices meet the same kind of text: Turkish workplace language full of
English terms, brand names, acronyms and Turkish names. These are the rules
that make them read it the way people say it. They live in
[`src/pronounce.rs`](../src/pronounce.rs) (Turkish voice) and
[`src/english.rs`](../src/english.rs) (English voice); pull requests with
better readings are welcome.

## Turkish voice (EMA Lightning)

EMA reads every letter the Turkish way. Before normalization, each word that
is not Turkish is rewritten in Turkish spelling, in this order:

1. **The caller's own readings** (`Hints::lexicon`), e.g. `SonicWall` → `Sonik Vol`.
   A team that says SQL as "es kyu el" adds it here.
2. **Built-in terms** (below), matched without case.
3. **Acronyms** (two or more capitals):
   - Turkish acronyms take Turkish letter names: KVKK → *ka ve ka ka*.
   - Acronyms said as a word stay as written: NATO, TÜBİTAK.
   - All others take English letter names: API → *ey pi ay*, PDF → *pi di ef*,
     KPI → *key pi ay*.
4. **English words** marked as foreign (`Hints::foreign`, e.g. by a language
   model), written in CamelCase, or spelled with w/q/x, from the CMU
   Pronouncing Dictionary respelled in Turkish: deadline → *dedlayn*.

A Turkish suffix after an apostrophe stays on the rewritten word
(API'ye → *ey pi ayye*, Jira'da → *jirada*), so the apostrophe is never read
aloud. A word is only treated as English when its spelling could be English
(`plausibly_english`), so Turkish words such as *maliyet* are never rewritten.

### Built-in terms

| Written | Said |
|---|---|
| jira | jira |
| java | cava |
| javascript | cava skript |
| typescript | tayp skript |
| linux | linuks |
| python | paytın |
| azure | ejır |
| github | git hab |
| gitlab | git lab |
| docker | dakır |
| kubernetes | kubernetis |
| teams | tims |
| slack | slek |
| zoom | zum |
| excel | eksel |
| outlook | autluk |
| google | gugıl |
| microsoft | maykrosoft |
| notion | noşın |
| confluence | konfluens |
| sonicwall | sonik vol |
| salesforce | seylsfors |
| whatsapp | vatsap |
| linkedin | linkdin |
| youtube | yutub |
| iphone | ayfon |
| macbook | mekbuk |
| windows | vindovs |
| SQL | si ku el |

### IT and security terms

2445 readings for the words of security alerts and IT tickets: products, abbreviations,
system and process names, attack tools and threat groups, and the English terms Turkish
SOC and IT teams keep. Two common readings are noted in the pull request that added them;
the other one can be set through `Hints::lexicon`.

#### Vendors, products and cloud services

| Written | Said |
|---|---|
| able | eybıl |
| abuseipdb | abyus ay pi di bi |
| accellion | akselyon |
| acrobat | akrobat |
| acronis | akronis |
| active | aktiv |
| activemq | aktiv em kyu |
| activesync | aktiv sink |
| acunetix | akunetiks |
| adminer | adminır |
| adobe | adobi |
| advisor | advayzır |
| airflow | er flo |
| airos | er o es |
| airtable | er teybıl |
| akamai | akamay |
| alcatel | alkatel |
| alertmanager | alırt menecır |
| alienvault | eylien volt |
| allied | elayd |
| almalinux | alma linuks |
| alpine | alpayn |
| amplify | amplifay |
| analytics | analitiks |
| analyzer | analayzır |
| anchore | enkor |
| ansible | ansibıl |
| anthropic | antropik |
| anyconnect | eni konekt |
| apache | apaçi |
| app | ep |
| appdynamics | ep daynamiks |
| apple | epıl |
| apps | eps |
| appsync | ep sink |
| aqua | akva |
| arc | ark |
| arch | arç |
| archer | arçır |
| arcserve | ark sörv |
| arctic | arktik |
| armor | armır |
| arpwatch | arp voç |
| artifactory | artifaktori |
| arubaos | aruba o es |
| assistant | asistınt |
| athena | atena |
| atlassian | atlasiyan |
| auditbeat | odit bit |
| auth0 | ot ziro |
| authenticator | otentikeytır |
| authentik | otentik |
| autodiscover | oto diskavır |
| automate | otomeyt |
| backblaze | bek bleyz |
| bacula | bakula |
| barracuda | barakuda |
| beanstalk | bin stok |
| beats | bits |
| been | bin |
| betternet | betırnet |
| betternetvpn | betırnet vi pi en |
| beyondtrust | biyond trast |
| bigip | big ay pi |
| bigquery | big kveri |
| bitbucket | bit baket |
| bitdefender | bit difendır |
| bittorrent | bit torent |
| bitwarden | bit vordın |
| blackboard | blek bord |
| blazeds | bleyz di es |
| bluecoat | blu kot |
| bluejeans | blu cinz |
| bluetooth | blutut |
| boot | but |
| bootstrap | but strep |
| bosch | boş |
| brave | breyv |
| broadcom | brodkom |
| brocade | brokeyd |
| brother | bradır |
| browser | brauzır |
| burp | börp |
| bus | bas |
| business | biznis |
| cacti | kakti |
| caddy | kedi |
| cakephp | keyk pi eyç pi |
| canary | keneri |
| canon | kanon |
| capture | kepçır |
| carbonite | karbonayt |
| cassandra | kasandra |
| catalyst | katalist |
| cato | keyto |
| ccleaner | si klinır |
| censys | sensis |
| center | sentır |
| centos | sentos |
| central | sentral |
| centreon | sentreon |
| centrify | sentrifay |
| ceph | sef |
| certbot | sört bot |
| cfengine | si ef encin |
| chat | çet |
| chatgpt | çet ci pi ti |
| checkmarx | çek marks |
| checkmk | çek em key |
| checkpoint | çekpoynt |
| chef | şef |
| chime | çaym |
| chrome | krom |
| chromebook | krom buk |
| chromeos | krom o es |
| chromium | kromyum |
| chronicle | kronikıl |
| ciena | siyena |
| circleci | sörkıl si ay |
| cisco | sisko |
| clair | kler |
| clamav | klem ey vi |
| claroty | klaroti |
| claude | klod |
| clearpass | klir pas |
| cleo | klio |
| clickhouse | klik haus |
| cloudengine | klaud encin |
| cloudflare | klaudfler |
| cloudformation | klaud formeyşın |
| cloudfront | klaud frant |
| cloudgen | klaud cen |
| cloudguard | klaud gard |
| cloudhsm | klaud eyç es em |
| cloudian | klaudiyan |
| cloudstack | klaud stek |
| cloudtrail | klaud treyl |
| cloudwatch | klaud voç |
| coat | kot |
| code | kod |
| codeartifact | kod artifakt |
| codecommit | kod komit |
| codepipeline | kod payp layn |
| cofense | kofens |
| cognito | kognito |
| cognos | kognos |
| cohesity | kohisiti |
| collabora | kolabora |
| collectd | kolekt di |
| commerce | komörs |
| commvault | komvolt |
| comodo | komodo |
| complete | komplit |
| compose | kompoz |
| composer | kompozır |
| comprehend | komprehend |
| compute | kompyut |
| comware | kom ver |
| connect | konekt |
| connectwise | konekt vayz |
| consul | konsıl |
| containerd | konteynır di |
| contrail | kontreyl |
| copilot | kopaylot |
| corelight | kor layt |
| cosmos | kozmos |
| couchbase | kauç beys |
| couchdb | kauç di bi |
| courier | kuriyır |
| coverity | koveriti |
| cpanel | si panel |
| craft | kraft |
| crashplan | kreş plan |
| creative | kriyeytiv |
| cribl | kribıl |
| crowdsec | kraud sek |
| crowdstrike | kraud strayk |
| crushftp | kraş ef ti pi |
| cuckoo | kuku |
| cyberark | sayber ark |
| cybereason | sayberizın |
| cyberghost | sayber gost |
| cyberoam | sayberom |
| cyberoamos | sayberom o es |
| cyberpanel | sayber panel |
| cylance | saylıns |
| cylanceoptics | saylıns optiks |
| cylanceprotect | saylıns protekt |
| cynet | saynet |
| cyrus | sayrıs |
| cytomic | saytomik |
| dameware | deym ver |
| darktrace | dark treys |
| dashlane | deş leyn |
| databricks | deyta briks |
| datadog | deyta dog |
| datagrip | deyta grip |
| db2 | di bi iki |
| dbeaver | di bivır |
| debian | debiyan |
| deep | dip |
| defend | difend |
| defender | difendır |
| delinea | delinya |
| dell | del |
| dependabot | dipendabot |
| detective | ditektiv |
| devops | dev ops |
| digicert | dici sört |
| digital | dicital |
| digitalocean | dicital oşın |
| direct | dayrekt |
| directory | direktori |
| discord | diskord |
| diskstation | disk steyşın |
| django | cango |
| documentdb | dokyument di bi |
| door | dor |
| dotnetnuke | dat net nuk |
| dovecot | davkot |
| draytek | dreytek |
| dropbear | drop ber |
| dropbox | drop boks |
| dynamics | daynamiks |
| dynamodb | daynamo di bi |
| dynatrace | daynatreys |
| ec2 | i si tu |
| edge | ec |
| edgecore | ec kor |
| elastic | elastik |
| elasticache | elastik keş |
| elasticsearch | elastik sörç |
| elastix | elastiks |
| electric | elektrik |
| encrypt | enkript |
| endian | endiyan |
| engine | encin |
| enterprise | enterpraz |
| entrust | entrast |
| epo | i pi o |
| ericsson | erikson |
| essentials | esenşılz |
| esxi | i es eks ay |
| etcd | et si di |
| eventlog | ivent log |
| exabeam | eksabim |
| exadata | eksa deyta |
| exchange | ikseynç |
| expedition | ekspedişın |
| experience | eksperiyıns |
| explorer | eksplorır |
| expressvpn | ekspres vi pi en |
| expressway | ekspres vey |
| extrahop | ekstra hop |
| extremexos | ekstrim eks o es |
| f5 | ef beş |
| face | feys |
| facebook | feys buk |
| fail2ban | feyl tu ban |
| falco | falko |
| falcon | falkon |
| fargate | far geyt |
| fastapi | fast ey pi ay |
| filebeat | fayl bit |
| filezilla | fayl zila |
| firebase | fayır beys |
| firebird | fayır börd |
| firebox | fayr boks |
| fireeye | fayr ay |
| firefox | fayr foks |
| firehose | fayr hoz |
| firepower | fayr pavır |
| fireware | fayr ver |
| flash | fleş |
| flasharray | fleş erey |
| flashpoint | fleş poynt |
| flask | flesk |
| fluentd | fluent di |
| focus | fokıs |
| forcepoint | fors poynt |
| forescout | for skaut |
| fortiadc | forti ey di si |
| fortiaiops | forti ey ay ops |
| fortianalyzer | forti analayzır |
| fortiap | forti ey pi |
| fortiauthenticator | forti otentikeytır |
| forticasb | forti kasbi |
| forticlient | forti klayent |
| forticloud | forti klaud |
| fortiddos | forti di dos |
| fortideceptor | forti diseptır |
| fortiedr | forti i di ar |
| fortiems | forti i em es |
| fortify | fortifay |
| fortigate | forti geyt |
| fortigslb | forti ci es el bi |
| fortiisolator | forti ayzoleytır |
| fortilan | forti lan |
| fortimanager | forti menecır |
| fortimonitor | forti monitır |
| fortinac | forti nak |
| fortindr | forti en di ar |
| fortinet | forti net |
| fortios | forti o es |
| fortipam | forti pam |
| fortisandbox | forti sendboks |
| fortisase | forti sasi |
| fortiswitchos | forti sviç o es |
| fortiwifi | forti vay fay |
| fortixdr | forti eks di ar |
| fortnite | fort nayt |
| foundry | faundri |
| framework | freymvörk |
| free | fri |
| freebsd | fri bi es di |
| freeipa | fri ay pi ey |
| freenas | fri nas |
| freepbx | fri pi bi eks |
| freeradius | fri radyus |
| freshdesk | freş desk |
| front | frant |
| fuel | fyuıl |
| fujitsu | fucitsu |
| functions | fankşınz |
| fusion | fyujın |
| future | fyuçır |
| gaia | gaya |
| genetec | cenetek |
| gentoo | centu |
| geoserver | ciyo sörvır |
| geotrust | ciyo trast |
| ghostscript | gost skript |
| gigabyte | gigabayt |
| gitea | git i |
| glacier | gleyşır |
| glassfish | glas fiş |
| globalprotect | global protekt |
| globalsign | global sayn |
| glusterfs | glaster ef es |
| gmail | ci meyl |
| gradle | greydıl |
| grandstream | grend strim |
| graph | graf |
| graphite | grafayt |
| gravityzone | graviti zon |
| graylog | greylog |
| greenbone | grin bon |
| groovy | gruvi |
| guacamole | gvakamoli |
| guard | gard |
| guardduty | gard dyuti |
| guardian | gardiyan |
| h3c | eyç üç si |
| hadoop | hadup |
| haproxy | eyç ey proksi |
| hashicorp | haşi korp |
| have | hev |
| hbase | eyç beys |
| heidisql | haydi es kü el |
| helix | heliks |
| hetzner | hetsnır |
| hewlett | hevlet |
| hibernate | hayberneyt |
| hikvision | hikvizyon |
| hillstone | hilston |
| hitachi | hitaçi |
| hive | hayv |
| hmailserver | eyç meyl sörvır |
| holavpn | hola vi pi en |
| home | hom |
| horde | hord |
| hotmail | hot meyl |
| huawei | huavey |
| hub | hab |
| hudson | hadsın |
| hugging | hagin |
| humio | hyumio |
| huntress | hantres |
| hyper | hayper |
| hyperflex | hayper fleks |
| hyperion | hayperiyon |
| iboss | ay bos |
| icinga | içinga |
| icloud | ay klaud |
| icontrol | ay kontrol |
| identity | aydentiti |
| idrac | ay drak |
| illustrator | ilüstreytır |
| imac | ay mek |
| imagemagick | imic mecik |
| incapsula | inkapsula |
| influxdb | influks di bi |
| insight | insayt |
| insightconnect | insayt konekt |
| insightidr | insayt ay di ar |
| insightvm | insayt vi em |
| inspector | inspektır |
| instinct | instinkt |
| intercept | intırsept |
| interscan | intır skan |
| intune | intyun |
| invicti | invikti |
| ios | ay o es |
| ipad | ay pad |
| ipados | ay pad o es |
| ipfire | ay pi fayr |
| isilon | aysılon |
| itunes | ay tyunz |
| ixia | iksiya |
| jabber | ceybır |
| jaeger | yeygır |
| jasperreports | caspır riports |
| jboss | cey bos |
| jenkins | cenkins |
| jetbrains | cet breyns |
| jetty | ceti |
| jfrog | cey frog |
| joe | co |
| joomla | cumla |
| jquery | cey kveri |
| jumpcloud | camp klaud |
| juniper | cunipır |
| junos | cunos |
| kaizala | kayzala |
| kamailio | kamayliyo |
| keepass | ki pas |
| key | ki |
| keycloak | ki klok |
| keyfactor | ki fektır |
| keysight | ki sayt |
| keyspaces | ki speysis |
| kinesis | kinisis |
| knowbe4 | no bi for |
| konica | konika |
| kubectl | kyub kontrol |
| kyocera | kiyosera |
| lacework | leyk vörk |
| lake | leyk |
| langflow | lang flo |
| lastpass | last pas |
| librenms | libre en em es |
| libreoffice | libre ofis |
| libreswan | libre svan |
| liferay | layf rey |
| lightsail | layt seyl |
| lighttpd | layti |
| linksys | linksis |
| litellm | layt el el em |
| loadmaster | lod mastır |
| log360 | log üç yüz altmış |
| log4j | log for cey |
| logic | locik |
| logitech | locitek |
| logrhythm | log ritım |
| logscale | log skeyl |
| logsign | log sayn |
| logstash | log steş |
| looker | lukır |
| lookout | lukaut |
| lucene | lusin |
| lucent | lusent |
| m365 | em üç yüz altmış beş |
| macie | meysi |
| macintosh | mekintoş |
| macos | mek o es |
| macrium | makrium |
| magento | macento |
| mailassure | meyl aşur |
| mailchimp | meyl çimp |
| mailcow | meyl kau |
| mailgun | meyl gan |
| mailjet | meyl cet |
| mailman | meyl men |
| maltiverse | maltivörs |
| malwarebytes | malver bayts |
| manageengine | menec encin |
| mandiant | mendiyant |
| manjaro | mancaro |
| mariadb | mariya di bi |
| mattermost | metırmost |
| maven | meyvın |
| mcafee | mekafi |
| mdaemon | em deymon |
| mediatek | medya tek |
| mediawiki | midya viki |
| mellanox | melanoks |
| memcached | mem keş di |
| memorydb | memori di bi |
| metabase | meta beys |
| metricbeat | metrik bit |
| micro | maykro |
| microstrategy | maykro stratıci |
| mimecast | maym kast |
| minecraft | mayn kraft |
| minio | minio |
| mitsubishi | mitsubişi |
| mlflow | em el flo |
| mobile | mobayl |
| modsecurity | mod sikyuriti |
| mongodb | mongo di bi |
| moodle | mudıl |
| morphisec | morfisek |
| moveit | muvit |
| mullvad | malvad |
| myanalytics | may analitiks |
| mysql | may es kü el |
| n8n | en eyt en |
| namecheap | neym çip |
| neo4j | neo for cey |
| netbsd | net bi es di |
| netdata | net deyta |
| netengine | net encin |
| netgate | net geyt |
| netgear | netgir |
| netlify | net lifay |
| netscaler | net skeylır |
| netscout | net skaut |
| netskope | netskop |
| netsparker | net sparkır |
| networker | net vörkır |
| networks | netvörks |
| netwrix | net riks |
| nexpose | neks poz |
| nextcloud | nekst klaud |
| nexus | neksus |
| ngrok | en grok |
| nighthawk | nayt hok |
| nimble | nimbıl |
| ninjaone | ninca van |
| nod32 | nod otuz iki |
| nodejs | nod ci es |
| nokia | nokya |
| nomachine | no maşin |
| nordvpn | nord vi pi en |
| nortonlifelock | norton layf lok |
| nosql | no es kü el |
| nsa | en es ey |
| nsfocus | en es fokıs |
| nssp | en es es pi |
| ntop | en top |
| ntopng | en top en ci |
| nutanix | nutaniks |
| nxlog | en eks log |
| o365 | o üç yüz altmış beş |
| october | oktobır |
| ofbiz | o ef biz |
| office | ofis |
| officeconnect | ofis konekt |
| officescan | ofis skan |
| ollama | olama |
| one | van |
| onion | anyın |
| online | onlayn |
| onlyoffice | onli ofis |
| openai | open ey ay |
| openbsd | open bi es di |
| opencart | open kart |
| opencti | open si ti ay |
| opendns | open di en es |
| openjdk | open cey di key |
| openldap | open el dap |
| openlitespeed | open layt spid |
| openmediavault | open midya volt |
| opennms | open en em es |
| openoffice | open ofis |
| openresty | open resti |
| openscap | open es kap |
| opensearch | open sörç |
| openshift | open şift |
| opensmtpd | open es em ti pi di |
| openssh | open es es eyç |
| openssl | open es es el |
| openstack | open stek |
| opensuse | open suze |
| openswan | open svan |
| opentelemetry | open telemetri |
| opentext | open tekst |
| openvas | open vas |
| openvpn | open vi pi en |
| openvz | open vi zi |
| opmanager | op menecır |
| opnsense | o pi en sens |
| opsgenie | ops cini |
| opsworks | ops vörks |
| oracle | orakıl |
| oracledb | orakıl di bi |
| orca | orka |
| orchestra | orkestra |
| oscommerce | os komörs |
| osquery | os kveri |
| osticket | os tiket |
| overwatch | ovır voç |
| ovhcloud | o vi eyç klaud |
| ovirt | o vört |
| owncloud | on klaud |
| packard | pekırd |
| packer | pekır |
| packetbeat | paket bit |
| packetfence | paket fens |
| paessler | pesler |
| pagerduty | peycır dyuti |
| parameter | parametır |
| paypal | pey pal |
| perdition | pördişın |
| perplexity | pörpleksiti |
| pfsense | pi ef sens |
| pgadmin | pi ci admin |
| philips | filips |
| photoshop | foto şop |
| phpmyadmin | pi eyç pi may admin |
| picus | pikus |
| pingfederate | ping federeyt |
| pingid | ping ay di |
| pl/sql | pi el es kü el |
| player | pleyır |
| plus | plas |
| podman | pod men |
| polycom | polikom |
| portainer | portaynır |
| postfix | post fiks |
| postgres | post gres |
| postgresql | post gres kü el |
| powerdns | pavır di en es |
| prestashop | presta şop |
| prevent | privent |
| primefaces | praym feysis |
| prisma | prizma |
| privatelink | prayvıt link |
| procurve | pro körv |
| proftpd | pro ef ti pi di |
| prolexic | proleksik |
| proliant | pro layant |
| prometheus | prometeus |
| proofpoint | pruf poynt |
| protonvpn | proton vi pi en |
| proxmox | proksmoks |
| proxysg | proksi es ci |
| psiphon | sayfon |
| publisher | pablişır |
| pulse | pals |
| pulseway | pals vey |
| puppet | papıt |
| pure | pyur |
| purview | pörvyu |
| putty | pati |
| pwned | pond |
| pypi | pay pi ay |
| qbittorrent | kyu bit torent |
| qlik | klik |
| qmail | kyu meyl |
| qradar | kyu radar |
| qualcomm | kvalkom |
| qualys | kvalis |
| quantum | kuantum |
| rabbitmq | rebit em kyu |
| rackspace | rak speys |
| racoon | rakun |
| radware | red ver |
| rails | reyls |
| rancher | rençır |
| rapid7 | repid seven |
| raspbian | raspiyan |
| react | riyakt |
| reader | ridır |
| realtek | riltek |
| realvnc | riyıl vi en si |
| recorded | rikordıd |
| redfish | red fiş |
| redshift | red şift |
| reflexion | rifleksın |
| rekognition | rekognişın |
| relic | relik |
| repository | ripozitori |
| restic | restik |
| richfaces | riç feysis |
| ricoh | riko |
| roblox | rob loks |
| rock | rok |
| rocketmq | roket em kyu |
| rocky | roki |
| roundcube | raund kyub |
| rspamd | ar spem di |
| ruby | rubi |
| ruckus | rakıs |
| ruijie | ruci |
| run | ran |
| s/4hana | es for hana |
| s3 | es üç |
| safeguard | seyf gard |
| sandblast | send blast |
| schneider | şnayder |
| screenconnect | skrin konekt |
| screenos | skrin o es |
| seafile | si fayl |
| seagate | si geyt |
| secret | sikrıt |
| secrets | sikrıts |
| sectigo | sektigo |
| secureworks | sikyur vörks |
| security | sikyuriti |
| securonix | sikyuroniks |
| sendmail | send meyl |
| sense | sens |
| sensor | sensır |
| sentinel | sentinıl |
| sentinelone | sentinıl van |
| serv | sörv |
| servicedesk | sörvis desk |
| servicenow | sörvis nav |
| shape | şeyp |
| shield | şild |
| shiro | şiro |
| shodan | şodan |
| shopify | şopifay |
| shorewall | şor vol |
| siemens | simens |
| siemplify | simplifay |
| silverlight | silvır layt |
| silverline | silvır layn |
| sitecore | sayt kor |
| sitefinity | sayt finiti |
| skyhigh | skay hay |
| skype | skayp |
| slackware | slek ver |
| smartsheet | smart şit |
| smoothwall | smut vol |
| snapchat | snep çet |
| snare | sner |
| snowball | sno bol |
| snowflake | sno fleyk |
| snyk | snik |
| socradar | sok radar |
| solarwinds | solar vinds |
| solr | solar |
| solution | solüşın |
| sonarqube | sonar kyub |
| sonatype | sonatayp |
| sonicos | sonik o es |
| sophos | sofos |
| sourcefire | sors fayr |
| spamassassin | spem asesin |
| spiderlabs | spaydır labs |
| splashtop | spleş top |
| splunk | splank |
| sqlite | es kü el layt |
| squid | skuid |
| squirrelmail | skuiril meyl |
| starwind | star vind |
| statsd | steyts di |
| stealthwatch | stelt voç |
| steam | stim |
| stellar | stelar |
| storagecraft | storic kraft |
| store | stor |
| stormshield | storm şild |
| stripe | strayp |
| struts | strats |
| studio | stüdyo |
| subversion | sab vörşın |
| sucuri | sukuri |
| sugarcrm | şugır si ar em |
| suite | svit |
| supabase | supa beys |
| supermicro | supır maykro |
| superonline | süper onlayn |
| superset | supır set |
| surfshark | sörf şark |
| suricata | surikata |
| swimlane | svim leyn |
| sybase | saybeys |
| symantec | simantek |
| symfony | simfoni |
| synacor | sinakor |
| synology | sinoloci |
| sysaid | sis eyd |
| sysdig | sisdig |
| systems | sistems |
| tableau | tablo |
| tailscale | teyl skeyl |
| tanium | tanyum |
| teamviewer | tim vyuvır |
| tenable | tenebıl |
| tencent | tensent |
| teradata | tera deyta |
| terraform | tera form |
| terramaster | tera mastır |
| tetration | tetreyşın |
| textract | tekst rakt |
| thehive | di hayv |
| thinkphp | tink pi eyç pi |
| thousandeyes | tauzınd ayz |
| threatcloud | tret klaud |
| threatconnect | tret konekt |
| threatsync | tret sink |
| thunderbird | tandır börd |
| thycotic | saykotik |
| tightvnc | tayt vi en si |
| timescaledb | taym skeyl di bi |
| timestream | taym strim |
| tines | taynz |
| tomcat | tomket |
| toshiba | toşiba |
| touchvpn | taç vi pi en |
| tower | tauır |
| traefik | trefik |
| traps | treps |
| travis | trevis |
| trellix | trelliks |
| tripwire | trip vayr |
| truenas | tru nas |
| trusted | trastıd |
| trustwave | trast veyv |
| tvos | ti vi o es |
| twilio | tuvilyo |
| twistlock | tvist lok |
| typo3 | taypo üç |
| ubiquiti | ubikiti |
| ultrasurf | ultra sörf |
| ultravnc | ultra vi en si |
| umbrella | ambrela |
| unbound | an baund |
| unitrends | yuni trends |
| unraid | an reyd |
| unrar | an rar |
| untangle | an tengıl |
| utorrent | yu torent |
| vade | veyd |
| vagrant | veygrınt |
| varnish | varniş |
| vault | volt |
| vbulletin | vi bulitin |
| veeam | vim |
| velociraptor | velosiraptor |
| veracode | vera kod |
| vercel | vörsel |
| verisign | veri sayn |
| viber | vayber |
| vipre | vayper |
| virtualbox | vörçuıl boks |
| virustotal | vayırs total |
| visio | vizyo |
| vision | vizın |
| visual | vijuıl |
| vmanage | vi menec |
| vmware | vi em ver |
| vodafone | vodafon |
| vpopmail | vi pop meyl |
| vrealize | vi riyılayz |
| vsan | vi san |
| vscode | vi es kod |
| vsftpd | vi es ef ti pi di |
| vshell | vi şel |
| vue | vyu |
| vxrail | vi eks reyl |
| wallix | valiks |
| wasabi | vasabi |
| watchguard | voç gard |
| watchos | voç o es |
| wazuh | vazu |
| webex | veb eks |
| webmin | veb min |
| webroot | veb rut |
| whatsup | vats ap |
| wifi | vayfay |
| wildfire | vayld fayr |
| winlogbeat | vin log bit |
| winrar | vin rar |
| winscp | vin es si pi |
| wireguard | vayr gard |
| wireshark | vayır şark |
| wolf | volf |
| woocommerce | vu komörs |
| word | vord |
| wordfence | vord fens |
| wordpad | vord ped |
| wordpress | vord pres |
| workday | vörk dey |
| workdocs | vörk doks |
| workers | vörkırs |
| workmail | vörk meyl |
| workspace | vörkspeys |
| workspaces | vörk speysis |
| worry | vori |
| xen | zen |
| xenapp | zen ep |
| xendesktop | zen desktop |
| xenserver | zen sörvır |
| xerox | zeroks |
| xiaomi | şaomi |
| xpanse | ekspans |
| xwiki | eks viki |
| yahoo | yahu |
| yammer | yemır |
| yealink | yilink |
| yubico | yubiko |
| yubikey | yubi ki |
| zammad | zemad |
| zapier | zepiyır |
| zeek | zik |
| zeromq | ziro em kyu |
| zerotier | ziro tayır |
| zigbee | zig bi |
| zonealarm | zon alarm |
| zscaler | zi skeylır |
| zyxel | zayzel |

#### Units and mixed-case abbreviations

| Written | Said |
|---|---|
| aes128 | ey i es yüz yirmi sekiz |
| aes256 | ey i es iki yüz elli altı |
| apis | ey pi ay ler |
| base64 | beys altmış dört |
| bind | baynd |
| bps | bit bölü saniye |
| c2 | si tu |
| cves | si vi i ler |
| ddos | di dos |
| dhcpv6 | di eyç si pi vi altı |
| doh | di o eyç |
| fido2 | fido iki |
| gb/s | gigabayt bölü saniye |
| gbit/s | gigabit bölü saniye |
| gbps | gigabit bölü saniye |
| geoip | ciyo ay pi |
| ghz | gigahertz |
| gib | gigabayt |
| grpc | ci ar pi si |
| hz | hertz |
| i/o | ay o |
| iaas | ay as |
| iac | ay ey si |
| icmpv6 | ay si em pi vi altı |
| iiot | ay ay o ti |
| ikev2 | ay key i vi iki |
| ioc | ay o si |
| iocs | ay o si ler |
| iot | ay o ti |
| ipsec | ay pi sek |
| ipv4 | ay pi vi dört |
| ipv6 | ay pi vi altı |
| iscsi | ay eskazi |
| iso/iec | iso ay i si |
| kbps | kilobit bölü saniye |
| khz | kilohertz |
| kib | kilobayt |
| kva | kilovolt amper |
| kw | kilovat |
| kwh | kilovat saat |
| l1 | el bir |
| l2 | el iki |
| l2tp | el iki ti pi |
| l3 | el üç |
| l4 | el dört |
| l7 | el yedi |
| mb/s | megabayt bölü saniye |
| mbit/s | megabit bölü saniye |
| mbps | megabit bölü saniye |
| md5 | em di beş |
| mdns | em di en es |
| mhz | megahertz |
| mib | megabayt |
| mitm | em ay ti em |
| nis2 | nis iki |
| nvme | en vi em i |
| nxdomain | en eks domeyn |
| oauth | o ot |
| oauth2 | o ot iki |
| p1 | pi bir |
| p2 | pi iki |
| p2p | pi tu pi |
| p3 | pi üç |
| p4 | pi dört |
| paas | pas |
| pbkdf2 | pi bi key di ef iki |
| pcie | pi si ay i |
| poc | pi o si |
| pop3 | pop üç |
| pppoe | pi pi pi o i |
| pps | paket bölü saniye |
| qos | kyu o es |
| raas | ras |
| rc4 | ar si dört |
| saas | sas |
| sha1 | şa bir |
| sha2 | şa iki |
| sha256 | şa iki yüz elli altı |
| sha384 | şa üç yüz seksen dört |
| sha512 | şa beş yüz on iki |
| smbv1 | es em bi vi bir |
| smbv2 | es em bi vi iki |
| smbv3 | es em bi vi üç |
| snmpv2 | es en em pi vi iki |
| snmpv3 | es en em pi vi üç |
| soc2 | sok iki |
| socks5 | soks beş |
| sqli | es kü el ay |
| sslv2 | es es el vi iki |
| sslv3 | es es el vi üç |
| syslog | sislog |
| tbps | terabit bölü saniye |
| tib | terabayt |
| ttps | ti ti pi ler |
| tubitak | tübitak |
| upnp | yu pi en pi |
| urls | yu ar el ler |
| utf8 | yu ti ef sekiz |
| voip | voyp |
| vpns | vi pi en ler |
| wpa2 | dabılyu pi ey iki |
| wpa3 | dabılyu pi ey üç |
| x509 | eks beş yüz dokuz |

#### Windows and Linux programs, services and log names

| Written | Said |
|---|---|
| activexobject | aktiv eks obcekt |
| adduser | ed yuzır |
| adfind | ad faynd |
| admins | admins |
| advapi32 | ed vey pi ay otuz iki |
| advfirewall | ed fayrvol |
| amcache | ey em keş |
| amd64 | ey em di altmış dört |
| anacron | anakron |
| appdata | ep deyta |
| archive | arkayv |
| audit | odit |
| auditctl | odit si ti el |
| auditd | odit di |
| auditpol | odit pol |
| aureport | o ripört |
| ausearch | o serç |
| auth | ot |
| authenticated | otentikeytıd |
| authority | otoriti |
| authorized | otorayzd |
| autoruns | oto ranz |
| awk | ok |
| bash | baş |
| bashrc | baş ar si |
| bcdedit | bi si di edit |
| bitsadmin | bits admin |
| bpf | bi pi ef |
| btmp | bi ti em pi |
| busybox | bizi boks |
| bzip2 | bi zip iki |
| cab | kab |
| capi2 | si ey pi ay iki |
| cat | ket |
| cd | si di |
| cdb | si di bi |
| certreq | sört rek |
| certutil | sört yutil |
| cgroup | si grup |
| cgroups | si grups |
| chattr | çi atr |
| chfn | çi ef en |
| chgrp | çi grup |
| childitem | çayld aytım |
| chkdsk | çek disk |
| chmod | çi mod |
| chown | çi on |
| chpasswd | çi pasvörd |
| chroot | çi rut |
| chsh | çi es eyç |
| cipher | sayfır |
| clear | klir |
| cmd | si em di |
| cmdkey | si em di ki |
| cmstp | si em es ti pi |
| comsvcs | kom es vi si es |
| conf | konf |
| conhost | kon host |
| consent | konsent |
| content | kontent |
| copy | kopi |
| cp | si pi |
| createdump | kreyt damp |
| createremotethread | kreyt rimot tred |
| createthread | kreyt tred |
| credssp | kred es es pi |
| cron | kron |
| crond | kron di |
| crontab | kron tab |
| crypt32 | kript otuz iki |
| csc | si es si |
| cscript | si skript |
| csh | si es eyç |
| csrss | si es ar es es |
| csvde | si es vi di i |
| ctfmon | si ti ef mon |
| cups | kaps |
| cupsd | kaps di |
| curl | körl |
| daemon | dimın |
| dbgcore | di bi ci kor |
| dbghelp | di bi ci help |
| dbus | di bas |
| dcdiag | di si dayag |
| dd | di di |
| deluser | del yuzır |
| device | divays |
| df | di ef |
| dhclient | di eyç klayınt |
| diskshadow | disk şedo |
| dism | dizm |
| dll | di el el |
| dllhost | di el el host |
| dmesg | di mesaj |
| dmg | di em ci |
| dnf | di en ef |
| dnscache | di en es keş |
| dnscmd | di en es si em di |
| dockerd | dakır di |
| downloadfile | daunlod fayl |
| downloadstring | daunlod string |
| dpkg | di pi key ci |
| dsquery | di es kveri |
| du | di yu |
| dwm | di dabılyu em |
| ebpf | i bi pi ef |
| ecdsa | i si di es ey |
| echo | eko |
| ed25519 | i di iki beş beş bir dokuz |
| editor | editör |
| encodedcommand | enkodıd komand |
| enforcing | enforsing |
| esentutl | esent yutil |
| etc | i ti si |
| event | ivent |
| eventid | ivent ay di |
| eventvwr | ivent vyuvır |
| everyone | evrivan |
| exe | ekse |
| exec | eksek |
| execve | eksek vi |
| expand | ekspand |
| expression | ekspreşın |
| extrac32 | ekstrak otuz iki |
| faillock | feyl lok |
| faillog | feyl log |
| fdisk | ef disk |
| find | faynd |
| findstr | faynd es ti ar |
| firewalld | fayrvol di |
| fltmc | ef el ti em si |
| fodhelper | fod helpır |
| forfiles | for fayls |
| frombase64string | from beys altmış dört string |
| fsutil | ef es yutil |
| ftpd | ef ti pi di |
| gatekeeper | geytkipır |
| gcc | ci si si |
| gdb | ci di bi |
| gdm | ci di em |
| getcap | get kap |
| getprocaddress | get prok adres |
| getty | get ti |
| glibc | ci lib si |
| gpasswd | ci pasvörd |
| gpedit | ci pi edit |
| gpg | ci pi ci |
| gpresult | ci pi rizalt |
| gpupdate | ci pi apdeyt |
| groupadd | grup ed |
| gzip | ci zip |
| hexdump | heks damp |
| history | histori |
| homebrew | hom bru |
| hostnamectl | host neym si ti el |
| hping3 | eyç ping üç |
| hta | eyç ti ey |
| httpd | eyç ti ti pi di |
| icacls | ay ey si el es |
| identifier | aydentifayır |
| ifconfig | ay ef konfig |
| inetpub | ay net pab |
| installutil | install yutil |
| interactive | interaktiv |
| iokit | ay o kit |
| ip6tables | ay pi sıks teybıls |
| ipconfig | ay pi konfig |
| iptables | ay pi teybıls |
| item | aytım |
| itemproperty | aytım propırti |
| journalctl | cörnıl si ti el |
| journald | cörnıl di |
| jq | cey kyu |
| jscript | cey skript |
| keyboard | kibord |
| keychain | ki çeyn |
| keys | kis |
| known | non |
| krb5 | kerberos beş |
| krbtgt | key ar bi ti ci ti |
| ksh | key es eyç |
| kthreadd | key tred di |
| kworker | key vörkır |
| launchctl | lonç si ti el |
| launchd | lonç di |
| launchdaemons | lonç dimınz |
| ldconfig | el di konfig |
| ldd | el di di |
| ldifde | el di ay ef di i |
| libc | lib si |
| ln | el en |
| lnk | el en key |
| localhost | lokal host |
| localservice | lokal sörvis |
| localsystem | lokal sistem |
| logcollector | log kolektır |
| loginctl | login si ti el |
| loginwindow | login vindov |
| logrotate | log roteyt |
| ls | el es |
| lsass | el sas |
| lsattr | el es atr |
| lsblk | el es bi el key |
| lscpu | el es si pi yu |
| lsm | el es em |
| lsmod | el es mod |
| lsof | el es o ef |
| ltrace | el treys |
| lxc | el eks si |
| lxd | el eks di |
| makecab | meyk kab |
| mavinject | mavin cekt |
| mdadm | em di ey di em |
| mkdir | em key dir |
| mkfifo | em key fayfo |
| mknod | em key nod |
| mmc | em em si |
| modprobe | mod prob |
| mofcomp | mof komp |
| mpcmdrun | em pi si em di ran |
| mpssvc | em pi es es vi si |
| msbuild | em es bild |
| msc | em es si |
| msconfig | em es konfig |
| msdt | em es di ti |
| mshta | em es eyç ti ey |
| msiexec | em es ay eksek |
| msiinstaller | em es ay instolır |
| msmpeng | em es em pi enjin |
| mstsc | em es ti es si |
| mtr | em ti ar |
| mv | em vi |
| nbtstat | en bi ti stat |
| nc | en si |
| ncat | en ket |
| netcat | net ket |
| netsh | net şel |
| netuser | net yuzır |
| networkcleartext | netvörk klirtekst |
| networkservice | netvörk sörvis |
| new | nyu |
| nft | en ef ti |
| nftables | en ef teybıls |
| nltest | en el test |
| nmap | en map |
| nobody | nobadi |
| nohup | no hap |
| nopasswd | no pasvörd |
| npm | en pi em |
| nsenter | en es enter |
| nslookup | en es lukap |
| ntdll | en ti di el el |
| ntdsutil | en ti di es yutil |
| ntlmv1 | en ti el em vi bir |
| ntlmv2 | en ti el em vi iki |
| ntoskrnl | en ti os kernel |
| ntpd | en ti pi di |
| ntuser | en ti yuzır |
| object | obcekt |
| odbcconf | o di bi si konf |
| openprocess | open proses |
| osascript | o es skript |
| ossec | osek |
| passwd | pasvörd |
| pgrep | pi grep |
| php | pi eyç pi |
| pkexec | pi key eksek |
| pkg | pi key ci |
| pkill | pi kil |
| plist | pi list |
| portproxy | port proksi |
| pptpd | pi pi ti pi di |
| preauth | pri ot |
| prefetch | pri feç |
| procdump | pros damp |
| procmon | pros mon |
| profile | profayl |
| promiscuous | promiskuıs |
| ps | pi es |
| ps1 | pi es bir |
| pscp | pi es si pi |
| psexec | pi es eksek |
| ptrace | pi treys |
| pts | pi ti es |
| pty | pi ti vay |
| publickey | pablik ki |
| pwd | pi dabılyu di |
| pwsh | pavır şel |
| python3 | paytın üç |
| quser | kyu yuzır |
| qwinsta | kyu vinsta |
| regasm | reg ey es em |
| registry | recistri |
| regsvcs | reg es vi si es |
| regsvr32 | reg es vi ar otuz iki |
| remoteregistry | rimot recistri |
| repadmin | rep admin |
| rhost | ar host |
| rlogin | ar login |
| rm | ar em |
| rmdir | ar em dir |
| rngd | ar en ci di |
| roaming | roming |
| robocopy | robokopi |
| root | rut |
| rootcheck | rut çek |
| rootkit | rutkit |
| rpcclient | ar pi si klayınt |
| rpcss | ar pi si es es |
| rpm | ar pi em |
| rsh | ar es eyç |
| rshd | ar es eyç di |
| rsync | ar sink |
| rsyslog | ar sislog |
| rsyslogd | ar sislog di |
| runas | ran ez |
| runc | ran si |
| rundll32 | ran di el el otuz iki |
| ruser | ar yuzır |
| sbin | es bin |
| sc | es si |
| schannel | es çenıl |
| scheduler | skedyulır |
| schtasks | es si eyç tasks |
| scp | es si pi |
| screensharingd | skrin şering di |
| script | skript |
| scrobj | es si ar o bi cey |
| sdelete | es dilit |
| searchindexer | sörç indeksır |
| seccomp | sek komp |
| secpol | sek pol |
| securityd | sikyuriti di |
| sedebugprivilege | si debag privilic |
| segfault | seg folt |
| selinux | es i linuks |
| services | sörvisis |
| setcap | set kap |
| setgid | set ci ay di |
| sethc | set eyç si |
| setspn | set es pi en |
| setuid | set yu ay di |
| sfc | es ef si |
| sftp | es ef ti pi |
| sh | es eyç |
| shell32 | şel otuz iki |
| shm | es eyç em |
| sigkill | sig kil |
| sigterm | sig törm |
| slui | es el yu ay |
| smartd | smart di |
| smbclient | es em bi klayınt |
| smbd | es em bi di |
| smss | es em es es |
| snmpd | es en em pi di |
| socat | so ket |
| spooler | spulır |
| spoolsv | spul es vi |
| spotlight | spotlayt |
| ss | es es |
| ssh2 | es es eyç iki |
| sshd | es es eyç di |
| sshpass | es es eyç pas |
| sssd | es es es di |
| strace | es treys |
| sudoers | sudo ırz |
| svchost | es vi si host |
| syscall | sis kol |
| syscheck | sis çek |
| syscollector | sis kolektır |
| sysctl | sis si ti el |
| sysinternals | sis internıls |
| syslogd | sislog di |
| sysmon | sismon |
| system | sistem |
| system32 | sistem otuz iki |
| systemctl | sistem si ti el |
| systemd | sistem di |
| systeminfo | sistem info |
| syswow64 | sis vov altmış dört |
| takeown | teyk on |
| taskhostw | task host dabılyu |
| taskmgr | task menecır |
| tccd | ti si si di |
| tcpdump | ti si pi damp |
| tcsh | ti si es eyç |
| termservice | törm sörvis |
| timedatectl | tayım deyt si ti el |
| tmp | ti em pi |
| tmux | ti maks |
| touch | taç |
| traceroute | treys rut |
| tracert | treys rut |
| trustedinstaller | trastıd instolır |
| tscon | ti es kon |
| tshark | ti şark |
| tty | ti ti vay |
| ufw | yu ef dabılyu |
| umask | yu mask |
| uname | yu neym |
| uniq | yunik |
| urlmon | yu ar el mon |
| user32 | yuzır otuz iki |
| useradd | yuzır ed |
| userdel | yuzır del |
| userinit | yuzır init |
| usermod | yuzır mod |
| users | yuzırs |
| usr | yu es ar |
| utilman | yutil men |
| utmp | yu ti em pi |
| vbs | vi bi es |
| vbscript | vi bi skript |
| verclsid | ver si el es ay di |
| viewer | vyuvır |
| virtualalloc | vörçuıl alok |
| virtualallocex | vörçuıl alok eks |
| vshadow | vi şedo |
| vssadmin | vi es es admin |
| w32time | dabılyu otuz iki tayım |
| wbadmin | dabılyu bi admin |
| webrequest | veb rikvest |
| werfault | ver folt |
| wevtutil | vevt yutil |
| wget | dabılyu get |
| whoami | hu em ay |
| win32 | vin otuz iki |
| windbg | vin di bi ci |
| winget | vin get |
| winhttp | vin eyç ti ti pi |
| wininet | vin inet |
| wininit | vin init |
| winlogon | vin logon |
| winmgmt | vin em ci em ti |
| winrm | vin ar em |
| winsxs | vin es eks es |
| wmic | dabılyu em ay si |
| wmiprvse | dabılyu em ay pi ar vi es i |
| workgroup | vörk grup |
| wow64 | vov altmış dört |
| writeprocessmemory | rayt proses memori |
| wscript | dabılyu skript |
| wscsvc | dabılyu es si es vi si |
| wsf | dabılyu es ef |
| wtmp | dabılyu ti em pi |
| wuauclt | dabılyu yu ey yu si el ti |
| wwwroot | dabılyu dabılyu dabılyu rut |
| x64 | eks altmış dört |
| x86 | eks seksen altı |
| xargs | eks args |
| xcopy | eks kopi |
| xmlhttp | eks em el eyç ti ti pi |
| xprotect | eks protekt |
| xrdp | eks ar di pi |
| xxd | eks eks di |
| xz | eks zi |
| zone | zon |
| zpool | zi pul |
| zsh | zi es eyç |
| zshrc | zi es eyç ar si |

#### Attack tools, malware families and threat groups

| Written | Said |
|---|---|
| acidpour | esid por |
| acidrain | esid reyn |
| adrecon | ey di rikon |
| agenttesla | eycınt tesla |
| anonghost | anon gost |
| anonymous | anonimıs |
| applejeus | epıl cus |
| apt1 | ey pi ti bir |
| apt10 | ey pi ti on |
| apt12 | ey pi ti on iki |
| apt15 | ey pi ti on beş |
| apt16 | ey pi ti on altı |
| apt17 | ey pi ti on yedi |
| apt18 | ey pi ti on sekiz |
| apt19 | ey pi ti on dokuz |
| apt2 | ey pi ti iki |
| apt27 | ey pi ti yirmi yedi |
| apt28 | ey pi ti yirmi sekiz |
| apt29 | ey pi ti yirmi dokuz |
| apt3 | ey pi ti üç |
| apt30 | ey pi ti otuz |
| apt31 | ey pi ti otuz bir |
| apt32 | ey pi ti otuz iki |
| apt33 | ey pi ti otuz üç |
| apt34 | ey pi ti otuz dört |
| apt35 | ey pi ti otuz beş |
| apt36 | ey pi ti otuz altı |
| apt37 | ey pi ti otuz yedi |
| apt38 | ey pi ti otuz sekiz |
| apt39 | ey pi ti otuz dokuz |
| apt40 | ey pi ti kırk |
| apt41 | ey pi ti kırk bir |
| apt42 | ey pi ti kırk iki |
| apt43 | ey pi ti kırk üç |
| apt44 | ey pi ti kırk dört |
| apt5 | ey pi ti beş |
| aquatic | akvatik |
| arpspoof | arp spuf |
| asyncrat | eysink rat |
| av3ngers | evencırs |
| avoslocker | avos lokır |
| azurehound | ejır haund |
| backdoordiplomacy | bekdor diplomasi |
| bad | bed |
| bankshot | bank şot |
| banshee | benşi |
| bashlite | baş layt |
| beacon | bikın |
| bear | ber |
| beef | bif |
| berserk | börsörk |
| bettercap | betır kep |
| bianlian | biyen liyen |
| black | blek |
| blackbasta | blek basta |
| blackenergy | blek enerci |
| bleed | blid |
| blizzard | blizırd |
| bloodhound | blad haund |
| blossom | blosım |
| brass | bras |
| brokers | brokırs |
| bruteratel | brut reytıl |
| bumblebee | bambılbi |
| byte | bayt |
| cactus | kaktüs |
| cactuspete | kaktüs pit |
| caddywiper | kedi vayper |
| cadet | kadet |
| callisto | kalisto |
| camouflage | kamuflaj |
| candiru | kandiru |
| carbanak | karbanak |
| carberp | karberp |
| carbon | karbın |
| careto | kareto |
| cedar | sidır |
| cerber | serber |
| cerberus | serberus |
| chafer | çeyfır |
| charcoal | çarkol |
| charming | çarming |
| chisel | çizıl |
| chollima | çolima |
| chopstick | çopstik |
| cicada | sıkeyda |
| cinnamon | sinamon |
| citrine | sitrin |
| cl0p | klop |
| cleaver | klivır |
| clop | klop |
| cobalt | kobalt |
| cobaltstrike | kobalt strayk |
| cobra | kobra |
| comment | koment |
| comrat | kom rat |
| conficker | konfiker |
| confucius | konfyuşıs |
| contagious | konteycıs |
| conti | konti |
| coreshell | kor şel |
| corp | korp |
| cotton | katın |
| covenant | kovenant |
| cozy | kozi |
| cozyduke | kozi dyuk |
| crackmapexec | krek map eksek |
| crimson | krimzın |
| crocodilus | krokodilus |
| crouching | krauçing |
| cyberav3ngers | sayber evencırs |
| cyclops | sayklops |
| daggerfly | dagır flay |
| darkcomet | dark komet |
| darkhydrus | dark haydrus |
| dcrat | di si rat |
| desert | dezırt |
| destroyer | distroyır |
| dharma | darma |
| diamond | dayamınd |
| dirbuster | dır bastır |
| dirsearch | dır sörç |
| dirty | dırti |
| donot | du not |
| doublepulsar | dabıl palsar |
| dragon | dragın |
| dragonfly | dregınflay |
| dragonforce | dragın fors |
| dratzarus | di rat zarus |
| dsniff | di snif |
| dukes | dyuks |
| dumpert | dampırt |
| duqu | dukyu |
| dust | dast |
| dyre | dayır |
| earth | ört |
| elephant | elifınt |
| emerald | emırıld |
| emissary | emisari |
| empire | empayır |
| energetic | enerjetik |
| equation | ikveyşın |
| estries | estris |
| eternalblue | itörnıl blu |
| eternalromance | itörnıl romens |
| ettercap | etır kep |
| evasive | ivasiv |
| evil | ivıl |
| evilginx | ivıl cinks |
| famous | feymıs |
| fancy | fensi |
| feroxbuster | feroks bastır |
| ffuf | ef ef yu ef |
| fin10 | fin on |
| fin11 | fin on bir |
| fin12 | fin on iki |
| fin13 | fin on üç |
| fin4 | fin dört |
| fin5 | fin beş |
| fin6 | fin altı |
| fin7 | fin yedi |
| fin8 | fin sekiz |
| flame | fleym |
| flying | flaying |
| forest | forıst |
| formbook | form buk |
| fscan | ef sken |
| gafgyt | gafgit |
| gandcrab | gend kreb |
| gang | geng |
| gh0st | gost |
| ghost | gost |
| ghostwriter | gost rayttır |
| gingham | gingım |
| gobuster | go bastır |
| godpotato | god poteyto |
| gootloader | gut lodır |
| gophish | go fiş |
| group | grup |
| gsecdump | ci sek damp |
| guloader | gu lodır |
| hack | hek |
| hafnium | hafniyum |
| halo | heylo |
| hancitor | hansitır |
| hashcat | haşket |
| havoc | hevok |
| hawkeye | hok ay |
| hazel | heyzıl |
| heartbleed | hart blid |
| hellokitty | helo kiti |
| hermeticwiper | hırmetik vayper |
| hermeticwizard | hırmetik vizırd |
| hidden | hidın |
| homeland | homlend |
| hound | haund |
| hunters | hantırs |
| hydra | haydra |
| icedid | ayst ay di |
| iloveyou | ay lav yu |
| imminent | iminınt |
| impacket | impaket |
| inkysquid | inki skuid |
| interlock | intırlok |
| international | intırneşınıl |
| inveigh | invey |
| invisibleferret | invizibıl ferıt |
| invoke | invok |
| isaacwiper | ayzık vayper |
| ivy | ayvi |
| jade | ceyd |
| john | con |
| joomscan | cum sken |
| jorgee | corci |
| juicypotato | cusi poteyto |
| justice | castis |
| kasha | kaşa |
| ke3chang | ke üç çang |
| keyplug | ki plag |
| kimsuky | kimsuki |
| kitten | kitın |
| koadic | koadik |
| kryptonite | kriptonayt |
| labyrinth | lebirint |
| latrodectus | latrodektus |
| lazagne | lazanya |
| leopard | lepırd |
| linen | linın |
| locker | lokır |
| lockergoga | lokır goga |
| locky | loki |
| log4shell | log for şel |
| lojax | lo ceks |
| luckymouse | laki maus |
| lusca | luska |
| lyceum | laysiyum |
| lynx | links |
| machete | maçete |
| magecart | meyc kart |
| magic | mecik |
| manatee | manati |
| manticore | mentikor |
| manuscrypt | manuskript |
| marbled | marbıld |
| marigold | merigold |
| masscan | mas sken |
| maze | meyz |
| medusalocker | medusa lokır |
| menupass | menyu pas |
| metasploit | metasployt |
| meterpreter | metırpretır |
| mgbot | em ci bot |
| midnight | midnayt |
| mimikatz | mimikats |
| mimipenguin | mimi pengüin |
| miniduke | mini dyuk |
| molerats | mol rets |
| monitor | monitır |
| moonstone | munston |
| moses | mozis |
| msfconsole | em es ef konsol |
| msfvenom | em es ef venom |
| muddyviper | madi vayper |
| mulberry | malberi |
| mustard | mastırd |
| mydoom | may dum |
| mythic | mitik |
| naikon | naykon |
| ncrack | en krek |
| neodymium | neodimyum |
| netexec | net eksek |
| netwalker | net vokır |
| newscaster | nyuz kestır |
| nimbus | nimbıs |
| nishang | nişang |
| njrat | en cey rat |
| noescape | no eskeyp |
| nopac | no pak |
| nuclei | nuklei |
| octo | okto |
| olympic | olimpik |
| patchwork | peç vörk |
| peach | piyç |
| periwinkle | perivinkıl |
| petitpotam | peti potam |
| phobos | fobos |
| phosphorus | fosforus |
| pinchy | pinçi |
| pioneer | payoniır |
| pipe | payp |
| pistachio | pistaşyo |
| poison | poyzın |
| poshc2 | poş si tu |
| powercat | pavır ket |
| powershell | pavır şel |
| powersploit | pavır sployt |
| powerstats | pavır stats |
| powerview | pavır viyu |
| predatory | predatıri |
| primitive | primitiv |
| promethium | prometyum |
| pupy | pupi |
| pwdump | pi dabılyu di damp |
| pwnkit | pon kit |
| pypykatz | pay pay kats |
| qakbot | kak bot |
| qbot | kyu bot |
| qilin | çilin |
| quasarrat | kuasar rat |
| rabbit | rebit |
| raccoon | rakun |
| ragnarlocker | ragnar lokır |
| raspberry | rasberi |
| ratel | reytıl |
| rclone | ar klon |
| reaver | rivır |
| regeorg | ri corc |
| regresshion | regreşın |
| remcos | remkos |
| remix | rimiks |
| revil | ri ivıl |
| rhadamanthys | radamantis |
| rhysida | rizida |
| ricochet | rikoşey |
| ripper | ripır |
| rocket | roket |
| roguepotato | rog poteyto |
| rokrat | rok rat |
| rubeus | rubiyus |
| ryuk | riyuk |
| safetykatz | seyfti kats |
| saint | seynt |
| samedit | semedit |
| sandstorm | sendstorm |
| sandworm | send vörm |
| sapphire | sefayr |
| scarcruft | skar kraft |
| scarred | skarıd |
| scattered | sketırd |
| sea | si |
| secretsdump | sikrıts damp |
| seedworm | sid vörm |
| shamoon | şamun |
| sharphound | şarp haund |
| sharpshooter | şarp şutır |
| shellshock | şel şok |
| shellter | şeltır |
| shimrat | şim rat |
| shrinklocker | şrink lokır |
| shuckworm | şak vörm |
| sidewinder | sayd vayndır |
| siegedsec | sijd sek |
| silent | saylınt |
| silenttrinity | saylınt triniti |
| skeleton | skeletın |
| sleet | sliyt |
| sliver | slivır |
| smbexec | es em bi eksek |
| smbghost | es em bi gost |
| smoke | smok |
| smokeloader | smok lodır |
| snaffler | sneflır |
| snake | sneyk |
| socgholish | sok golış |
| society | sosayıti |
| sofacy | sofasi |
| spandex | spendeks |
| sparrow | sperov |
| spider | spaydır |
| spring4shell | spring for şel |
| sqlmap | es kü el map |
| staff | stef |
| stardust | stardast |
| static | statik |
| stone | ston |
| strike | strayk |
| stuxnet | stuksnet |
| sunburst | sanbörst |
| sunspot | sanspot |
| sweetpotato | svit poteyto |
| systembc | sistım bi si |
| ta416 | ti ey dört yüz on altı |
| ta453 | ti ey dört yüz elli üç |
| ta505 | ti ey beş yüz beş |
| ta551 | ti ey beş yüz elli bir |
| ta577 | ti ey beş yüz yetmiş yedi |
| team | tim |
| teamtnt | tim ti en ti |
| teardrop | tirdrop |
| teslacrypt | tesla kript |
| thallium | talyum |
| toddycat | todi ket |
| tortoise | tortıs |
| transparent | trensperınt |
| tribe | trayb |
| trufflehog | trufıl hog |
| tsar | çar |
| turk | türk |
| turtle | törtıl |
| typhoon | tayfun |
| unc1151 | yu en si on bir elli bir |
| unc2452 | yu en si yirmi dört elli iki |
| unc3944 | yu en si otuz dokuz kırk dört |
| vanguard | vangard |
| velvet | velvıt |
| venomous | venomıs |
| vice | vays |
| violet | vayolet |
| viper | vayper |
| vivern | vivırn |
| vixen | viksın |
| void | voyd |
| volatile | volıtayl |
| voodoo | vudu |
| vpnfilter | vi pi en filtır |
| w3af | dabılyu üç ey ef |
| wannacry | vana kray |
| wannacrypt | vana kript |
| warrior | vorıyır |
| warzonerat | vorzon rat |
| wastedlocker | veystıd lokır |
| waterbug | votır bag |
| wfuzz | dabılyu faz |
| whisper | visper |
| whispergate | visper geyt |
| wifite | vayfayt |
| wmiexec | dabılyu em ay eksek |
| wpscan | dabılyu pi sken |
| xloader | eks lodır |
| xmrig | eks em rig |
| xorddos | eksor di dos |
| xworm | eks vörm |
| ysoserial | vay so siriyel |
| zebrocy | zebrosi |
| zenmap | zen map |
| zerologon | ziro logon |
| zirconium | zirkonyum |
| zloader | zi lodır |
| zmap | zi map |
| zmeu | zi em i yu |

#### Security terms kept in English in Turkish speech

| Written | Said |
|---|---|
| abuse | abyus |
| access | ekses |
| account | akaunt |
| accounts | akaunts |
| actor | aktör |
| admin | admin |
| advanced | edvanst |
| adversary | edvörseri |
| agent | eycınt |
| allowlist | alaulist |
| amplification | emplifikeyşın |
| application | eplikeyşın |
| arbitrary | arbitreri |
| attachment | ataçmınt |
| attack | atak |
| automated | otomeytıd |
| autostart | otostart |
| availability | eveylıbiliti |
| average | everic |
| backdoor | bekdor |
| backup | bekap |
| balancer | balansır |
| balancing | balansing |
| bare | ber |
| baseline | beyslayn |
| beaconing | bikıning |
| benchmark | benç mark |
| binary | bayneri |
| bitcoin | bitkoyn |
| blackhole | blekhol |
| blacklist | bleklist |
| blacklisted | bleklistıd |
| blockchain | blokçeyn |
| blocklist | bloklist |
| blue | blu |
| bootkit | butkit |
| bootloader | butlodır |
| bounty | baunti |
| brain | breyn |
| brand | brend |
| breach | briç |
| broker | brokır |
| brute | brut |
| bucket | baket |
| buffer | bafır |
| bug | bag |
| by | bay |
| bypass | baypas |
| cache | keş |
| carding | karding |
| cause | koz |
| chain | çeyn |
| checksum | çeksam |
| click | klik |
| clickjacking | klikceking |
| client | klayınt |
| cloud | klaud |
| cluster | klastır |
| coinminer | koynmaynır |
| collection | kolekşın |
| collector | kolektır |
| combo | kombo |
| combolist | kombolist |
| command | komand |
| compliance | komplayıns |
| compromise | kompromayz |
| compromised | kompromayzd |
| concept | konsept |
| condition | kondişın |
| container | konteynır |
| containment | konteynmınt |
| control | kontrol |
| controller | kontrolır |
| cookie | kuki |
| cookies | kukis |
| cracking | kreking |
| crash | kreş |
| crashed | kreşt |
| crawler | krolır |
| create | kriyeyt |
| credential | kredenşıl |
| credentials | kredenşıls |
| cross | kros |
| crypter | kriptır |
| cryptojacking | kriptoceking |
| cryptominer | kriptomaynır |
| cyber | sayber |
| cybersecurity | sayber sikyuriti |
| dashboard | deşbord |
| day | dey |
| dcshadow | di si şedo |
| dcsync | di si sink |
| decode | dikod |
| decoded | dikodıd |
| decoder | dikodır |
| defacement | difeysmınt |
| default | difolt |
| defense | difens |
| defenses | difensis |
| denial | dinayıl |
| denylist | dinaylist |
| deploy | diploy |
| deployment | diploymınt |
| depth | dept |
| deserialization | disiriılayzeyşın |
| destruction | distrakşın |
| development | develapmınt |
| dictionary | dikşıneri |
| disable | diseybıl |
| disaster | dizastır |
| discovery | diskavıri |
| domain | domeyn |
| doppelgänging | dapılgenging |
| double | dabıl |
| downgrade | daungreyd |
| download | daunlod |
| downloader | daunlodır |
| downtime | dauntaym |
| drive | drayv |
| driver | drayvır |
| dropper | dropır |
| dump | damp |
| dumping | damping |
| egress | igres |
| elevation | eleveyşın |
| email | imeyl |
| encode | enkod |
| encoded | enkodıd |
| encoder | enkodır |
| encrypted | enkriptıd |
| endpoint | endpoynt |
| endpoints | endpoynts |
| engineering | encıniring |
| enumeration | inumıreyşın |
| escalate | eskaleyt |
| escalated | eskaleytıd |
| escalation | eskaleyşın |
| escape | eskeyp |
| evasion | iveyjın |
| execution | eksikyuşın |
| exfiltrate | eksfiltreyt |
| exfiltrated | eksfiltreytıd |
| exploitation | eksployteyşın |
| external | ekstörnıl |
| facing | feysing |
| failback | feylbek |
| failover | feylovır |
| false | fols |
| fatigue | fatig |
| feed | fid |
| file | fayl |
| fileless | faylles |
| filename | faylneym |
| files | fayls |
| firewall | fayrvol |
| firmware | förmver |
| flood | flad |
| force | fors |
| forcing | forsing |
| forensic | forensik |
| forensics | forensiks |
| forgery | forcıri |
| fraud | frod |
| fuzzing | fazing |
| golden | goldın |
| guessing | gesing |
| hacked | hekt |
| hacker | hekır |
| hacking | heking |
| hacktivist | hektivist |
| handshake | hendşeyk |
| hardening | hardıning |
| harvesting | harvısting |
| hash | heş |
| hashes | heşiz |
| heap | hip |
| heartbeat | hartbit |
| high | hay |
| hijack | haycek |
| hijacked | haycekt |
| hijacking | hayceking |
| hole | hol |
| hollowing | holoving |
| honeynet | haninet |
| honeypot | hanipot |
| hook | huk |
| hooking | huking |
| hostname | hostneym |
| hunter | hantır |
| hunting | hanting |
| hypervisor | haypırvayzır |
| impact | impekt |
| impair | imper |
| impairment | impermınt |
| impersonation | impörsoneyşın |
| implant | implent |
| incident | insidınt |
| inclusion | inklujın |
| indicator | indikeytır |
| indicators | indikeytırs |
| information | informeyşın |
| infostealer | infostilır |
| ingress | ingres |
| initial | inişıl |
| injection | incekşın |
| insecure | insikyur |
| insider | insaydır |
| integer | intıcır |
| integrity | integriti |
| intelligence | intelicıns |
| interface | interfeys |
| interpreter | intörpritır |
| jailbreak | ceylbreyk |
| keepalive | kip elayv |
| kerberoasting | kerberosting |
| kernel | kernel |
| keylogger | kiloger |
| keylogging | kiloging |
| kill | kil |
| land | lend |
| landscape | lendskeyp |
| latency | leytınsi |
| lateral | laterıl |
| layer | leyır |
| leak | lik |
| leaked | likt |
| least | list |
| load | lod |
| loader | lodır |
| loading | loding |
| local | lokal |
| lockout | lokaut |
| logout | logaut |
| loopback | lupbek |
| machine | maşin |
| mail | meyl |
| mailbox | meylboks |
| malvertising | malvörtayzing |
| malware | malver |
| man | men |
| management | menecmınt |
| manager | menecır |
| manipulation | manipyuleyşın |
| masquerade | maskıreyd |
| masqueraded | maskıreydıd |
| masquerading | maskıreyding |
| mechanism | mekanizım |
| memory | memori |
| microservice | maykrosörvis |
| middle | midıl |
| mitigation | mitigeyşın |
| mode | mod |
| modify | modifay |
| movement | muvmınt |
| namespace | neymspeys |
| nation | neyşın |
| negative | negatif |
| netmask | netmesk |
| network | netvörk |
| node | nod |
| obfuscated | obfaskeytıd |
| obfuscation | obfaskeyşın |
| of | ov |
| off | of |
| out | aut |
| outage | autic |
| over | ovır |
| overpass | ovırpas |
| pass | pas |
| password | pasvörd |
| patch | peç |
| patching | peçing |
| path | pat |
| payload | peylod |
| persistence | pörsistıns |
| persistent | pörsistınt |
| phishing | fişing |
| pivoting | pivıting |
| playbook | pleybuk |
| point | poynt |
| poisoning | poyzıning |
| policy | polisi |
| positive | pozitif |
| privilege | privilic |
| process | proses |
| proof | pruf |
| protection | protekşın |
| protocol | protokol |
| public | pablik |
| purple | pörpıl |
| quishing | kuişing |
| race | reys |
| rate | reyt |
| reconnaissance | rikonisıns |
| recovery | rikavıri |
| relationship | rileyşınşip |
| relay | riley |
| remediation | rimidieyşın |
| remote | rimot |
| removal | rimuvıl |
| replay | ripley |
| reputation | repyuteyşın |
| request | rikuest |
| resource | risors |
| response | rispans |
| restore | ristor |
| reverse | rivörs |
| rogue | rog |
| rollback | rolbek |
| router | rutır |
| runbook | ranbuk |
| sandbox | sendboks |
| sandboxing | sendboksing |
| scan | sken |
| scanner | skenır |
| scanning | skening |
| scheduled | skedyuld |
| scraping | skreyping |
| scripting | skripting |
| server | sörvır |
| service | sörvis |
| session | seşın |
| sessions | seşıns |
| shell | şel |
| shellcode | şelkod |
| shutdown | şatdaun |
| side | sayd |
| sideloading | saydloding |
| silver | silvır |
| sinkhole | sinkhol |
| smishing | smişing |
| snapshot | snepşot |
| sniffer | snifır |
| sniffing | snifing |
| spear | spir |
| spearphishing | spirfişing |
| spike | spayk |
| sponsored | sponsırd |
| spoof | spuf |
| spoofed | spuft |
| spoofing | spufing |
| spray | sprey |
| spraying | spreying |
| stack | stek |
| standby | stendbay |
| state | steyt |
| steal | stil |
| stealer | stilır |
| stealth | stelt |
| storage | storic |
| stuffing | stafing |
| subdomain | sabdomeyn |
| subnet | sabnet |
| supply | sıplay |
| surface | sörfıs |
| switch | sviç |
| table | teybıl |
| takedown | teykdaun |
| takeover | teykovır |
| tamper | tempır |
| tampering | tempıring |
| the | dı |
| theft | teft |
| thread | tred |
| threat | tret |
| throttling | trotling |
| ticket | tiket |
| timeout | taymaut |
| timestamp | taymstemp |
| timestomp | taymstomp |
| token | tokın |
| tokens | tokıns |
| tool | tul |
| tools | tuls |
| traversal | travörsıl |
| triage | triyaj |
| triggered | trigırd |
| trojan | troyan |
| true | tru |
| trust | trast |
| tuesday | tuzdey |
| twin | tvin |
| typosquatting | tayposkvoting |
| unsecured | ansikyurd |
| update | apdeyt |
| upgrade | apgreyd |
| uplink | aplink |
| upload | aplod |
| uptime | aptaym |
| user | yuzır |
| valid | velid |
| vector | vektır |
| virtual | vörçuıl |
| vishing | vişing |
| watchdog | voçdog |
| webshell | vebşel |
| worker | vörkır |
| workstation | vörk steyşın |
| worm | vörm |
| zero | ziro |

#### Acronyms with their own reading

| Written | Said |
|---|---|
| ABAC | ey bek |
| AIDE | eyd |
| ALPHV | alfa vi |
| APISIX | ey pi ay siks |
| ASCII | aski |
| BIOS | bayos |
| BITS | bits |
| BOOTP | but pi |
| CASB | kasbi |
| CERT | sört |
| CIDR | sayder |
| CIFS | sifs |
| CISA | sisa |
| CISO | siso |
| CNAME | si neym |
| COBIT | kobit |
| CORS | kors |
| CSIRT | si sört |
| DCOM | di kom |
| DELETE | dilit |
| DKIM | di kim |
| DMARC | di mark |
| DNAT | di nat |
| DNSSEC | di en es sek |
| DR | di ar |
| EICAR | aykar |
| ENISA | enisa |
| FAIL | feyl |
| FIDO | fido |
| FIN | fin |
| FIPS | fips |
| GB | gigabayt |
| HIPAA | hipa |
| IDOR | aydor |
| IPAM | ay pam |
| ISO | iso |
| ITIL | aytil |
| JSON | ceyson |
| KB | kilobayt |
| LDAP | el dap |
| LDAPS | el dap es |
| MAC | mek |
| MB | megabayt |
| MIME | mayım |
| MISP | misp |
| MITRE | maytır |
| MSSQL | em es es kü el |
| NAC | nak |
| NAXSI | naksi |
| NGINX | enjin eks |
| NIC | nik |
| NIST | nist |
| NOC | nok |
| NVIDIA | envidya |
| NVRAM | en vi ram |
| OK | okey |
| ONTAP | on tap |
| OSCAP | o es kap |
| OSINT | osint |
| OSSIM | osim |
| OWASP | ovasp |
| PB | petabayt |
| PCAP | pi kep |
| PEAR | per |
| PIN | pin |
| PIX | piks |
| QEMU | kyu emyu |
| QNAP | kyu nap |
| RADIUS | radyus |
| RAID | reyd |
| RBAC | ar bek |
| SAML | samıl |
| SASE | sasi |
| SBOM | es bom |
| SCADA | skada |
| SCSI | eskazi |
| SDWAN | es di van |
| SHA | şa |
| SIEM | siem |
| SIM | sim |
| SIP | sip |
| SNAT | es nat |
| SOAP | sop |
| SOAR | sor |
| SOC | sok |
| SOCKS | soks |
| SOX | soks |
| STIX | stiks |
| SUSE | suze |
| SYN | sin |
| SYSVOL | sis vol |
| TAXII | taksi |
| TB | terabayt |
| TIBCO | tibko |
| TTNET | te te net |
| VIP | vip |
| VLAN | vilan |
| VXLAN | vi eks lan |
| WAF | vaf |
| WAN | van |
| WEP | vep |
| WHOIS | hu iz |
| WLAN | dabılyu lan |
| YAML | yamıl |
| ZIP | zip |

### Turkish acronyms (Turkish letter names)

KVKK, SGK, SSK, KDV, ÖTV, TBMM, AB, ABD, TL, İK, TC, TCMB, SPK, BDDK, MEB, YÖK, PTT, THY, TRT, AVM, İSO, İTO, TOBB, TÜİK, BİST, MHRS, EFT, TCKN, VKN, KEP, İBB, ABB, AKP, CHP, MHP, HDP, TSK, MİT, SGM, YKS, LGS, KPSS, ALES, YDS, TMSF, EPDK, BTK, GİB, BGYS, BKM, MKK, TSE

### Acronyms said as a word

TÜBİTAK, ASELSAN, ROKETSAN, HAVELSAN, KOSGEB, NATO, NASA, IBAN, MERSİS, KOBİ, UNESCO, UNICEF, FIFA, UEFA, OPEC, SWIFT, ARP, DAT, DOS, ESET, GET, LAN, LED, MASAK, NAS, NAT, OVAL, PAM, PEM, POST, PUT, RAM, RAR, RAT, REST, ROM, SAM, SAN, SAP, SATA, TOR, USOM, VERBİS, YARA

## English voice (Kokoro-82M)

English text is turned into Kokoro's phonemes by a Rust port of the
dictionary path of [misaki](https://github.com/hexgrad/misaki): its gold and
silver dictionaries, the special cases (a/an/the/to/in), -s/-ed/-ing stems,
stress on capitals and spoken numbers. It matches misaki on 241 of 241 test
words. There is no espeak fallback:

- Words the dictionaries do not know are, in Turkish workplace text, mostly
  Turkish names, so they are read with Turkish spelling (stress on the last
  syllable), e.g. *Ayşe*, *Mehmet*.
- Acronyms are spelled out with English letter names.
- Tech words missing from the dictionaries:

| Written | Phonemes |
|---|---|
| jira | `ʤˈiɹə` |
| kubernetes | `kˌubəɹnˈɛtiz` |
| sonicwall | `sˈɑnɪkwˌɔl` |
| kvkk | `kˌAvˌikˌAkˈA` |
| github | `ɡˈɪthˌʌb` |
| gitlab | `ɡˈɪtlˌæb` |
| devops | `dˈɛvˌɑps` |
| saas | `sˈæs` |
| figma | `fˈɪɡmə` |
