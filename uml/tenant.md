# Tenant 模型关系概述

 * Tenant（租户）:

    * 拥有多个用户（User）
    * 拥有多个应用（App）
    * 拥有多个模型提供商（ModelProvider）
    * 设置多个工作流（Workflow）
    * 设置多个插件（Plugin）


* User（用户）

    * 归属于一个租户（Tenant）


* App（应用）:

    * 归属于一个租户（Tenant）
    * 拥有多个应用模型配置（AppModelConfig）
    * 指定一个应用模型配置（AppModelConfig）
    * 指定一个工作流（Workflow）

* AppModelConfig（应用模型配置）:

    * 归属于一个应用（App）
    * 使用一个模型提供商（ModelProvider）

* ModelProvider（模型提供商）:

    * 归属于一个租户（Tenant）
    * 被多个应用模型配置（AppModelConfig）使用

* Workflow（工作流）:

    * 归属于一个租户（Tenant）
    * 被多个应用（App）使用



# UML关系表达
* 租户（Tenant）与其他实体的关系
    * Tenant → User: 一对多关系
    * Tenant → App: 一对多关系
    * Tenant → ModelProvider: 一对多关系
    * Tenant → Workflow: 一对多关系

* 用户（User）与租户（Tenant）的关系
    * User → Tenant: 多对一关系
    * 应用（App）与其他实体的关系
    * App → Tenant: 多对一关系
    * App → AppModelConfig: 一对多关系
    * App → Workflow: 多对一关系

* 应用模型配置（AppModelConfig）与其他实体的关系
    * AppModelConfig → App: 多对一关系
    * AppModelConfig → ModelProvider: 多对一关系
    * 模型提供商（ModelProvider）与租户（Tenant）的关系
    * ModelProvider → Tenant: 多对一关系
    * 工作流（Workflow）与其他实体的关系
    * Workflow → Tenant: 多对一关系

# UML关系图形表达

以下是各个模型间的关系，用UML的关系表达式总结如下：

租户（Tenant） 和 用户（User）：

```
Tenant "1"  -- "0..*" User
租户（Tenant） 和 应用（App）：
```

```
Tenant "1"  -- "0..*" App
租户（Tenant） 和 模型提供商（ModelProvider）：
```

```
Tenant "1"  -- "0..*" ModelProvider
租户（Tenant） 和 工作流（Workflow）：
```

```
Tenant "1"  -- "0..*" Workflow
用户（User） 和 租户（Tenant）：
```

```
User "0..*"  -- "1" Tenant
应用（App） 和 租户（Tenant）：
```

```
App "0..*"  -- "1" Tenant
应用（App） 和 应用模型配置（AppModelConfig）：
```

```
App "1"  -- "0..*" AppModelConfig
应用（App） 和 工作流（Workflow）：
```

```
App "0..*"  -- "1" Workflow
应用模型配置（AppModelConfig） 和 应用（App）：
```

```
AppModelConfig "0..*"  -- "1" App
应用模型配置（AppModelConfig） 和 模型提供商（ModelProvider）：
```

```
AppModelConfig "0..*"  -- "1" ModelProvider
模型提供商（ModelProvider） 和 租户（Tenant）：
```

```
ModelProvider "0..*"  -- "1" Tenant
工作流（Workflow） 和 租户（Tenant）：
```

```
Workflow "0..*"  -- "1" Tenant
