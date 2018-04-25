## 政务云迁移计划

### 网络安全域以及应用
 - 办公安全域
 - 运维安全域

```
   运维支撑系统
    - 跳板机(jumpserver)
    - 认证系统(LDAP Server)
    - 部署系统(Ansbile Controller)
    - 配置系统(CMDB)
    - 监控系统(Prometheus server + grafana + alertmanager)
    - 应用监控(Pinpoint Server)
    - 数据库(RDS)
    - 日志中心(loghub)
```
 - 对外服务安全域
```
   zcy 应用
   - web-web
   - web-admin
   - web-middle
   - web-customer
   - web-inquiry
   - fixed-hotel-web
   - fixed-web
   - web-car
   - web-protocol
   - web-supplier
   - web-commission
   - web-contract
   - web-project-manage
   - experts-web
   - web-statistics
   - web-reverse
   - web-salesarea
   - workflow-center
   - web-announcement
   - web-plansieve
   - web-assist
   - web-athena
   - web-lasvegas
   - web-finance-report
   - web-credit
   - web-qualification
   - web-subscribe
   - web-aggregated
``` 
 - 可对外访问安全域
 ```
   zcy 应用
    - web-bidding
    - identity-center
    - ca-center
    - web-uaa
    - web-agency
    - web-member
    - message-center
    - extra-center
    - mybank-center
    - web-settlement
    - 3rd-data
    - ccgp-center
    - web-finance-infrastructure
    - web-finance-budget
    - web-bidding-open
    - web-systool
    - filecenter
    - web-vienna
    - web-health
    - web-health-hall
    - trading-protocol-center
    - data-channel-center
 ```
 - 可访问数据库安全域
```
   - item-center
   - trade-center
   - inquiry-center
   - fixed-district-center
   - protocol-center
   - supplier-center
   - search-center
   - resource-center
   - settlement-center
   - user-center
   - agency-center
   - experts-center
   - management-center
   - fixed-insurance-center
   - fixed-repair-center
   - zoss-web
   - canal-consumer-center
   - canal-producer-center
   - notice-center
   - announcement-center
   - gpcatalog-center
   - salesarea-center
   - agent-order-center
   - warning-center
   - workday-center
   - backlog-center
   - web-metadata
   - metadata-center
   - assist-center
   - transit-credit-center
   - district-center
   - lasvegas-center
   - finance-backlog-center
   - finance-infrastructure-center
   - qualification-center
   - finance-report-center
   - new-backlog-center
   - credit-center
   - vaccine-center
   - transaction-performance-center
   - subscribe-center
   - item-microservice-center
   - user-server
```
 - 中间件安全域
 - 非敏感数据安全域
 - 敏感数据安全域 
### 事情列表
 - 1. 资源预估以及申请budget
 - 2. 网络规划以及资源申请
 - 3. 机器申请以及支撑系统迁移
   - 跳板机(jumpserver)
   - 认证系统(LDAP Server)
   - 部署系统(Ansbile Controller)
   - 配置系统(CMDB)
   - 监控系统(Prometheus server + grafana + alertmanager)
   - 应用监控(Pinpoint Server)
   - 数据库(RDS)
   - 日志中心(loghub)
 - 4. 数据迁移
   - oss数据迁移
   - RDS数据迁移
 - 4. 机器申请以及政采云平台迁移
   - WAF
   - 负载均衡(SLB)
   - Nginx
   - elasticsearch集群
   - 阿里云Redis
     - 数据
     - 配置
   - 数据库(RDS)
     - 数据
     - 配置(白名单+配置参数)
   - ons
   - oss
   - cdn
   - 配置中心
   - 应用迁移
 - 5. 开放平台迁移
   - Ocean 数据(RDS)
   - Ocean 缓存(redis)
   - Ocean 应用
 - 6. CMS迁移(帮助中心，规则中心，新网站)
 - 7. 平台功能测试以及验证

### 可能会遇到的困难