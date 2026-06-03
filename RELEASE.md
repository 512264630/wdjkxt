# 温度监控系统

## 版本信息
- 发布日期：2026-06-03
- 分支：release-2026-06-03

## 功能特性
- MQTT消息接收（支持多种主题格式）
- 数据库存储（SQLite/MySQL）
- 温度数据采集与存储
- 告警检测与MQTT告警发布
- REST API接口服务
- 支持多种数据格式（JSON/纯数字）
- 高温/低温告警阈值可配置

## 系统架构
```
├── config.py              # 项目配置
├── server.py              # 主程序入口
├── requirements.txt       # 依赖清单
├── schema.sql             # MySQL建表脚本
├── api/
│   └── routes.py          # REST API接口
├── models/
│   └── __init__.py        # 数据库模型
├── mqtt_client/
│   └── client.py          # MQTT客户端
└── utils/
    ├── alert.py           # 告警服务
    └── db.py              # 数据库工具
```

## 配置说明

### MQTT配置
```
MQTT_BROKER=128.26.20.101
MQTT_PORT=1883
MQTT_TOPICS=temp_monitor/+/data,device/temp/#
```

### 告警阈值
```
ALERT_MIN_TEMP=-10.0
ALERT_MAX_TEMP=30.0
```

## 快速开始

### 1. 安装依赖
```bash
pip install -r requirements.txt
```

### 2. 配置环境变量
复制并编辑 `.env` 文件。

### 3. 启动服务
```bash
python server.py
```

### 4. API访问
健康检查：`GET http://127.0.0.1:5000/api/health`

---

*此版本发布于2026年6月3日*