# Fofa-grammar

> 基本所有语法都是经过测试的，项目持续完善更新中......
>
> 语法多变，可按需进行组合测试需要的，多个版本和语法情况自行测试需要的系统和版本。
>
> 搭配 Fofa_Viewer 食用更佳！
>
> 有任何问题请提 issue！！

**各位姥可 Star 保存项目，在线搜索使用，欢迎各位常来 👋。**

---

## 目录

- [语法说明](#语法说明)
- [FOFA 语法速查](#fofa-语法速查)
- [OA](#oa)
- [CMS](#cms)
- [WEB](#web)
- [摄像头 / 视频监控](#摄像头--视频监控)
- [中间件 / 大数据 / 组件](#中间件--大数据--组件)
- [安全产品 / EDR / 堡垒机](#安全产品--edr--堡垒机)
- [常见开发框架 / CMS](#常见开发框架--cms)
- [备注](#备注)

---

## 语法说明

- FOFA 中 `==` 为完全匹配（合法，速度更快），`!=` 为不等于，逻辑运算符为 `&&`、`||`，可用 `()` 分组。
- 模糊搜索使用 `=*` 配合通配符 `*`（任意数量字符）、`?`（单字符）。
- 本仓库已剔除误用的 `web.body`、`web.icon`、`app.name` 等鹰图（Quake/Hunter）专属字段，统一替换为 FOFA 字段（`body=`、`icon_hash=`、`app=`）。

---

## FOFA 语法速查

> 核对自 fofa.info 官方文档及公开资料

```
# 字段（弱匹配 = / 精确匹配 ==）
title="beijing"                        # 标题
header="elastic"                       # HTTP 头
body="网络空间测绘"                      # HTML 正文
domain="qq.com"                        # 根域名
domain=="qq.com"                       # 根域名精确匹配
host=".gov.cn"                         # URL/Host 包含
icon_hash="-247388890"                 # favicon 哈希（高级会员）
ip="1.1.1.1"                           # IP 匹配
ip="220.181.111.1/24"                  # C 段资产
port="6379"                            # 端口
status_code="402"                      # HTTP 状态码
protocol="quic"                        # 协议类型
base_protocol="udp"                    # 基础协议
country="CN"                           # 国家
region="HeNan"                         # 行政区
city="HanDan"                          # 城市
ip_country / ip_region / ip_city       # IP 维度地区过滤
cert="baidu"                           # 证书内容
cert.subject="Oracle Corporation"      # 证书持有者
cert.issuer="DigiCert"                 # 证书颁发者
cert.is_valid=true                     # 证书是否有效（高级会员）
banner="users"                         # 服务 Banner
type=service                           # 资产类型（service/subdomain）
os="centos"                            # 操作系统
server=="Microsoft-IIS/10"             # 服务端类型（完全匹配）
app="Microsoft-Exchange"               # 应用/产品
after="2017" && before="2017-10-01"    # 时间范围
ip_after="2021-03-18" / ip_before="2019-09-09"  # IP 维度时间
asn="19551" / org="Amazon.com, Inc."   # ASN / 组织
is_fraud=false / is_honeypot=false     # 排除仿冒/蜜罐（部分高级会员）
is_ipv6=true / is_domain=true          # IPv6 / 域名资产
port_size="6" / port_size_gt="6" / port_size_lt="12"  # 开放端口数量（会员）
ip_ports="80,161"                      # 同时开放多个端口的 IP
icp="京ICP证030173号"                   # 备案号（网站类资产）

# 逻辑运算符
&&   并且          ||   或者          !=   不等于          ==   完全匹配

# 模糊搜索（=* 配合通配符 * / ?）
banner*="5.?.*"      protocol*="snmp*"      port*="????"

# 高级组合示例
title="powered by" && title!="discuz"
body="content=WordPress" || (header="X-Pingback" && header="/xmlrpc.php" && body="/wp-includes/") && host="gov.cn"
app="Joomla" && is_domain=true && status_code=200 && (country="CN" || country="US")
```

---

## OA

```
通达OA:                 app="TDXK-通达OA" app="通达OA网络智能办公系统"
万户OA:                 app="万户网络-ezOFFICE"
用友OA:                 title="用友U8-OA" title="FE协作"
用友NC:                 icon_hash="1085941792" app="用友-UFIDA-NC" body="UClient.dmg"
用友NCCloud:            app="用友-NC-Cloud"
用友 GRP-U8:            title="用友GRP-U8行政事业内控管理软件"
用友 ERP-NC:            app="用友-UFIDA-NC"
用友 YonBIP:            body="NCCloud"
用友 时空KSOA:          app="用友-时空KSOA"
用友移动系统管理平台:    app="用友-移动系统管理"
用友 U8+CRM:            title="U8CRM"
泛微OA E-Cology:        app="泛微-协同办公OA"
泛微OA E-Weaver:        app="泛微-E-Weaver"
泛微OA E-Office:        app="泛微-EOffice"
泛微OA E-Bridge:        title="泛微云桥e-Bridge"
致远OA:                 app="致远互联-OA"
致远OA A8:              title="致远A8-V5协同管理软件 V6.1sp1" app="致远互联-OA" && title="V8.0SP2" title="A8-m"
致远OA A6:              body="yyoa" && app="致远互联-OA" title="致远A8+协同管理软件.A6"
蓝凌OA:                 app="Landray-OA系统"
帆软OA:                 body="isSupportForgetPwd"
极限OA:                 icon_hash="1967132225"
金蝶OA:                 app="Apusic-公司产品" && title=="欢迎使用Apusic应用服务器"
金蝶 EAS:               app="Kingdee-EAS"
金蝶云星空 ERP:         app="金蝶云星空-管理中心"
源天OA:                 body="/vmain/login.jsp"
红帆OA:                 app="红帆-ioffice" body="./iOffice/prg/welcome/GetBoxyStatus.ashx?mode=login"
金和OA:                 app="金和网络-金和OA" app="Jinher-OA"
致翔OA:                 app="致翔软件-致翔OA"
信呼OA:                 app="信呼协同办公系统"
智明OA:                 app="智明协同-SmartOA"
一米OA:                 app="一米OA"
华天动力OA:             app="华天动力-OA8000"
新点OA:                 app="新点OA"
O2OA:                   title=="O2OA"
企望制造:               title="企望制造ERP系统"
```

---

## CMS

```
禅道:       title="用户登录 - 禅道" app="易软天创-禅道系统"
emlog:      app="EMLOG"
Anchor:     body="Anchor CMS" && body="themes/default/img/favicon.png"
CxCMS:      "Powered by CxCms"
WeiPHP:     app="weiphp"
Pd-CMS:     "pb-cms"
发货100:    icon_hash="1420424513"
DocCMS:     app="Doccms"
ZZZCMS:     app="zzzcms"
AspCMS:     app="ASPCMS"
CmsEasy:    body="cmseasyedit"
YzmCMS:     app="YzmCMS"
极致CMS:    icon_hash="1657387632"
齐博CMS:    app="齐博软件-v7"
OpenSNS:    icon_hash="1167011145"
DedeCMS:    app="DedeCMS" body="DedeCMS_V5.8.1"
PbootCMS:   app="PBOOTCMS"
狮子鱼CMS:  body="/seller.php?s=/Public/login"
ShopXO:     app="ShopXO企业级B2C电商系统提供商"
WeiPHP3.0:  app="weiphp"
ezEIP:      body="ezEIP"
华宜互联:   body="华宜网络"
原创先锋:   body="https://www.bjycxf.com"
```

---

## WEB

```
Hue:                                title="Hue - 欢迎使用 Hue"
NPS:                                body="serializeArray()" && body="/login/verify"
H3C IMC:                            "/imc/login.jsf" && body="/imc/javax.faces.resource/images/login_help.png.jsf?ln=primefaces-imc-new-webui"
H3C SecPath堡垒机:                  app="H3C-SecPath-运维审计系统" && body="2018"
YApi:                               app="YApi"
三汇SMG:                            body="text ml10 mr20" && title="网关管理软件"
瑞友:                               "CASMain.XGI?cmd=GetDirApp" && title=="瑞友应用虚拟化系统"
用友 畅捷通T+:                       app="畅捷通-TPlus"
用友 畅捷通远程通:                   body="远程通CHANJET_Remote"
汇文:                               app="汇文软件-书目检索系统"
金笛:                               app="金笛短信中间件(WEB版)"
亿邮电子:                           body="亿邮电子邮件系统"
金山:                               title="在线安装-V8+终端安全系统Web控制台"
安天:                               title="高级可持续威胁安全检测系统"
科迈:                               app="科迈-RAS系统"
科达:                               app="MTS转码服务器"
科达:                               "网络键盘控制台"
绿盟:                               app="NSFOCUS-UTS综合威胁探针"
绿盟BAS日志数据安全性分析系统:       body="WebApi/encrypt/js-sha1/build/sha1.min.js"
绿盟 UTS综合威胁探针:               app="NSFOCUS-UTS综合威胁探针"
浪潮ClusterEngineV4.0:              title="TSCEV4.0"
Dapr:                               "Dapr Dashboard"
GLPI:                               title="GLPI"
Fhem FileLog_logWrapper:            title=="Home, Sweet Home"
Cacti:                              app="Cacti-监控系统"
Nexus:                              app="Nexus-Repository-Manager"
Casbin:                             title="Casdoor"
GitLab:                             app="GitLab"
深信服应用交付报表系统:              app="SANGFOR-应用交付管理系统"
深信服行为感知系统:                  body="isHighPerformance : !!SFIsHighPerformance,"
深信服日志中心:                      body="isHighPerformance : !!SFIsHighPerformance,"
七牛云:                             title="七牛Logkit配置文件助手"
天融信:                             app="天融信-TopApp-LB-负载均衡系统"
孚盟云:                             title="孚盟云 "
飞视美:                             app="飞视美-视频会议系统"
Konga:                              "konga"
Joomla:                             app="Joomla"
AVEVA InTouch安全网关:              body="InTouch Access Anywhere"
Harbor:                             title="Harbor"
Roxy-Wi:                            app="HAProxy-WI"
Gerapy:                             title="Gerapy"
Jellyfin:                           app="Jellyfin"
Jellyfin stream.mp3:                title='Jellyfin' || body='http://jellyfin.media'
Dogtag:                             title="Identity Management"
Webmin:                             app="webmin"
Grafana:                            app="Grafana_Labs-公司产品"
Cerebro:                            app="Cerebro"
Franklin:                           "Franklin Fueling Systems"
ICEFlow:                            title="ICEFLOW VPN Router"
MKdocs:                             title="My Docs"
KubePi:                             "kubepi"
MLflow:                             app="MLflow"
Crawlab:                            title="Crawlab"
IceWarp:                            app="IceWarp-公司产品"
Dolibarr:                           "Dolibarr"
信诺瑞得:                           app="WiseGrid慧敏应用交付网关"
吉拉科技:                           "Supperd By 吉拉科技"
零视科技:                           title="H5S视频平台|WEB"
银达汇智:                           "汇智信息" && title=="智慧综合管理平台登入"
蓝海卓越:                           title=="蓝海卓越计费管理系统"
畅捷CRM:                            title="畅捷CRM"
紫光档案管理系统:                   app="紫光档案管理系统"
众望网络:                           "微议管理系统"
图创软件:                           "广州图创" && country="CN" && body="/interlib/common/"
昆石网络:                           app="VOS-VOS3000"
中科网威:                           "中科网威" && "/direct"
会捷通云视讯:                       body="/him/api/rest/v1.0/node/role"
久其财务报表:                       body="/netrep/"
魅课:                               app="OMEETING-OM视频会议"
安美数字:                           "酒店宽带运营"
V2Board:                            title="V2Board"
OneBlog:                            app="OneBlog开源博客后台管理系统"
XXL-JOB:                            app="XXL-JOB" || title="任务调度中心"
Lanproxy:                           header="Server: LPS-0.1"
Webgrind:                           app="Webgrind"
ShowDoc:                            app="ShowDoc"
F5 BIG-IP:                          icon_hash="-335242539" title="BIG-IP® ;- Redirect"
Bitbucket:                          title="Log in - Bitbucket"
WiseGiga:                           app="WISEGIGA-NAS"
Evolucare:                          body="ECSimaging"
Metabase:                           app="metabase"
SolarView:                          body="SolarView Compact" && title=="Top"
Appspace:                           app="Sign-in-to-Appspace-Core"
PowerJob:                           app="PowerJob"
TamronOS:                           app="TamronOS-IPTV系统"
Node-RED:                           title="Node-RED"
云时空ERP:                          title="云时空社会化商业ERP"
银澎云计算:                         app="Hanming-Video-Conferencing"
齐治堡垒机:                         app="齐治科技-堡垒机"
和信创天云:                         "和信下一代云桌面VENGD"
Go-fastdfs:                         "go-fastdfs"
kkFileView:                         body="kkFileView"
EasyImage:                          app="EasyImage-简单图床"
SpiderFlow:                         title=="SpiderFlow"
LimeSurvey:                         app="LimeSurvey"
SonarQube:                          app="sonarQube-代码管理"
JeecgBoot:                          app="JeecgBoot-企业级低代码平台"
极通EWEBS:                          app="新软科技-极通EWEBS"
Riskscanner:                        title="Riskscanner"
JumpServer:                         app="FIT2CLOUD-JumpServer-堡垒机"
nginxWebUI:                         title="nginxwebui"
TerraMaster:                        "TerraMaster" && header="TOS"
eGroupWare:                         app="EGROUPWARE-产品"
imo 云办公室:                       app="iMO-云办公室"
若依管理系统:                       app="若依-管理系统"
MeterSphere:                        app="MeterSphere"
KubeOperator:                       app="KubeOperator"
Atlassian:                          app="ATLASSIAN-JIRA"
Alibaba Canal:                      title="Canal Admin"
Alibaba Nacos:                      app="NACOS"
中远麒麟:                           cert.subject="Baolei"
Citrix XenMobile:                   title="XenMobile"
MessageSolution:                    title="MessageSolution Enterprise Email Archiving (EEA)"
Alibaba AnyProxy:                   "anyproxy"
CMA客诉管理系统:                    title="CMA客诉管理系统手机端"
Jupyter Notebook:                   app="Jupyter-Notebook" && body="Terminal"
Adobe ColdFusion:                   app="Adobe-ColdFusion"
Atlassian Bitbucket:                app="ATLASSIAN-Bitbucket"
Atlassian Confluence:               app="ATLASSIAN-Confluence"
龙璟科技:                           title="电池能量管理系统 BEMS"
魅课:                               app="OMEETING-OM视频会议"
阿尔法科技:                         body="河南阿尔法科技有限公司"
银达汇智:                           "汇智信息" && title="智慧综合管理平台登入"
网御星云:                           title="网页防篡改系统"
章管家:                             "章管家登录-公章在外防私盖"
汉王人脸考勤管理系统:               title="汉王人脸考勤管理系统"
杭州法源软件:                       icon_hash="2018105215" || title="实践教学平台 - 杭州法源软件开发有限公司"
智慧校园管理系统:                   body="DC_Login/QYSignUp"
拓尔思 TRS:                         "TRS媒资管理系统登录页面"
思迪数据:                           "思迪数据"
思福迪堡垒机:                       "Logbase运维安全管理系统"
安徽阳光心健:                       icon_hash="-320896955"
亿赛通:                             title="电子文档安全管理系统" app="亿赛通-电子文档安全管理系统"
Coremail:                           app="Coremail邮件系统"
E-message:                          title="emessage 设置: 数据库设置 - 标准连接"
vCenter:                            title="+ ID_VC_Welcome +"
Jenkins:                            app="Jenkins"
openfire:                           body="Openfire"
Fortigate:                          app="FORTINET-SSLVPN"
D-link:                             app="D_Link-DCS-4622"
联软科技:                           "UniSSOView"
宏景HCM:                            app="HJSOFT-HCM" body="宏景软件 版权所有" body="/images/hcm/themes/"
中移禹路由器:                       title="互联世界 物联未来-登录"
Casbin:                             title="Casdoor"
motionEye:                          banner="motionEye"
大华智慧园区综合管理平台:           body="/WPMS/asset/lib/gridster/"
海康威视综合安防管理平台 HIKVISION:  app="HIKVISION-iSecure-Center"
iVMS-8700综合安防管理平台:          icon_hash="-911494769" body="/views/home/file/installPackage.rar" header="ISMS_8700_Sessionname"
畅捷通 CRM:                         icon_hash="-1068428644"
H3C IMC智能管理中心:                body="iMC来宾接入自助管理系统" body="/imc/javax.faces.resource/images/login_help.png.jsf?ln=primefaces-imc-new-webui"
百胜容器云管理平台 飞致云KubePi:    "KubePi"
金盘微信管理平台:                   "./js/module/echat/echarts-angular.js"
APACHE-ActiveMQ:                    app="APACHE-ActiveMQ"
```

---

## 摄像头 / 视频监控

> 核对自公开漏洞与测绘资料

```
海康威视综合安防:       app="HIKVISION-iSecure-Center"
海康 iVMS-8700:         icon_hash="-911494769" body="/views/home/file/installPackage.rar" header="ISMS_8700_Sessionname"
海康联网网关/流媒体:    body="杭州海康威视系统技术有限公司 版权所有"
大华城市安防监控:       body="attachment_downloadByUrlAtt.action"
大华智慧园区:           body="/WPMS/asset/lib/gridster/"
宇视网络视频录像机 ISC: app="uniview-ISC"
宇视摄像头:             product="Uniview" || title="IP Camera"
ACTi 摄像头:            app="ACTi-视频监控"
Finetree 5MP 摄像头:    app="Finetree-5MP-Network-Camera"
九安视频监控:           app="CCTV-Cameras"
通用 IP 摄像头:         title="Live View" || title="IP Camera" || title="WebCam"
RTSP 摄像头:            protocol="rtsp" && (title="Live View" || title="IP Camera")
海康品牌(多字段):       vendor="Hikvision" || product="HIKVISION" || title="Hikvision"
大华品牌(多字段):       vendor="Dahua" || product="Dahua" || title="Live View"
```

---

## 中间件 / 大数据 / 组件

> 核对自 cn-sec 等公开测绘命令

```
Apache HTTPd:           server="Apache/2.4.49" || server="Apache"
Apache Shiro:           app="Apache-Shiro"
Apache Struts2:         app="struts2"
Apache OFBiz:           app="Apache_OFBiz"
Apache Cocoon:          app="Apache-Cocoon"
Apache Solr:            app="APACHE-Solr"
Apache Spark:           app="APACHE-Spark" || app="APACHE-Spark-Jobs"
Apache Flink:           app="Apache Flink"
Apache Hadoop YARN:     app="APACHE-hadoop-YARN"
Apache Druid:           title="Apache Druid"
Apache Kylin:           app="APACHE-kylin"
Apache Superset:        body="Apache Superset"
Apache Zeppelin:        icon_hash="960250052"
Apache IoTDB:           icon_hash="-1447497181"
Apache ShenYu Gateway:  title=="ShenYu Gateway"
Apache CouchDB:         port="4369" && body="couchdb"
Weblogic:               server="weblogic" port="7001" || app="Oracle-Weblogic_interface_7001"
Tomcat:                 app="APACHE-Tomcat" || header="Server: Apache-Coyote"
Nginx:                  header="Server: nginx" || server="nginx"
Elasticsearch:          app="Elasticsearch" || body="cluster_name"
Redis:                  protocol="redis"
MySQL:                  protocol="mysql"
MSSQL:                  protocol="mssql"
Oracle:                 protocol="oracle"
ACME mini_httpd:        app="ACME-mini_httpd"
```

---

## 安全产品 / EDR / 堡垒机

```
360新天擎:          title="360新天擎"
奇安信天擎:         app="奇安信-天擎"
JumpServer堡垒机:   app="FIT2CLOUD-JumpServer-堡垒机"
齐治堡垒机:         app="齐治科技-堡垒机"
H3C SecPath堡垒机:  app="H3C-SecPath-运维审计系统"
思福迪堡垒机:       body="Logbase运维安全管理系统"
绿盟 UTS探针:       app="NSFOCUS-UTS综合威胁探针"
深信服应用交付:     app="SANGFOR-应用交付管理系统"
F5 BIG-IP:          icon_hash="-335242539" || app="f5-BIGIP"
Fortinet SSLVPN:    app="FORTINET-SSLVPN"
```

---

## 常见开发框架 / CMS

```
WordPress:       app="WordPress" || body="wp-content/themes"
DedeCMS:         app="DedeCMS"
Discuz!:         app="Discuz!"
ThinkPHP:        app="ThinkPHP"
Spring Boot:     header="X-Application-Context" || body="Whitelabel Error Page"
Shiro:           app="Apache-Shiro" || header="rememberme=deleteMe"
Confluence:      app="ATLASSIAN-Confluence"
Jira:            app="ATLASSIAN-JIRA"
GitLab:          app="GitLab"
Jenkins:         app="Jenkins" || icon_hash="-1859841920"
```

---

## 备注

- `icon_hash` 数值随系统版本/图标变更可能失效，建议组合 `app=` / `body=` / `title=` 多字段交叉验证。
- `vendor`、`product` 字段为部分会员可用，不可用时改用 `app=` / `title=` / `body=` 等价语法。
