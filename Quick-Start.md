# 快速开始
---
## 使用案例
Business Service购买商品的业务逻辑。整个业务逻辑由3个微服务驱动:
* Storage service: 扣除给定商品的库存量.
* Order service: 根据采购需求创建订单.
* Account service: 借记用户帐户上的余额.
## 请求逻辑
![请求逻辑](https://github.com/itrickzhang/spring-boot-starter-seata/blob/master/doc/images/%E8%B0%83%E7%94%A8%E9%80%BB%E8%BE%91.jpg)
## 集成
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-seata</artifactId>
    <version>${project.version}</version>
</dependency>
```
## 使用
使用注解@GlobalTransactional
```
    @GlobalTransactional(timeoutMills = 300000, name = "spring-cloud-demo-tx")
    @RequestMapping(value = "/fescar/feign", method = RequestMethod.GET, produces = "application/json")
    public String feign() {
        LOGGER.info("business Service Begin ... xid: " + RootContext.getXID());
        String result = storageService.storage(COMMODITY_CODE, ORDER_COUNT);
        if (!SUCCESS.equals(result)) {
            throw new RuntimeException();
        }
        result = orderService.order(USER_ID, COMMODITY_CODE, ORDER_COUNT);
        if (!SUCCESS.equals(result)) {
            throw new RuntimeException();
        }
        return SUCCESS;
    }
```