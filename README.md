> [!IMPORTANT]
> **中国香港 24 元/月套餐已下架。**
>
> 根据[阿里云官方停售公告](https://help.aliyun.com/zh/simple-application-server/announcement-on-end-of-sale-of-some-sas-instance-types)，自 **2026 年 4 月 20 日**起，本项目默认使用的套餐（`swas.s2.c2m1s40b30t1.un`）已停止新购。已购实例可继续使用、续费和升级。
>
> 如需新购，请先用 `ListPlans` 查询在售套餐，核对价格后再修改 `sample.py` 中的 `plan_id`。

# 阿里云香港轻量应用服务器购买脚本

用 Python 调用阿里云 [CreateInstances](https://help.aliyun.com/zh/simple-application-server/developer-reference/api-swas-open-2020-06-01-createinstances/) 接口，购买中国香港地域的轻量应用服务器。适合提前选好套餐和镜像，在指定时间通过宝塔计划任务执行。

运行一次 [sample.py](sample.py)，脚本就提交一次创建请求并打印结果。脚本不会等待放货、轮询库存或在缺货后重试。

> [!WARNING]
> **执行脚本会尝试下单并扣费。** 项目名中的「24 元」指最初的目标套餐，脚本没有价格上限。下单前请在阿里云核对实际价格、库存和账户余额。放货时间可能变化，定时执行也无法保证买到。

## 1. 安装依赖

以下命令适用于已安装 Git 和 Python 3 的 Linux 或 macOS 环境。

```bash
git clone https://github.com/tiyusheng/aliyunlightweight24cny.git
cd aliyunlightweight24cny
python3 -m venv .venv
source .venv/bin/activate
python -m pip install alibabacloud-swas-open20200601 alibabacloud-tea-openapi \
  alibabacloud-tea-util alibabacloud-tea-console
```

## 2. 核对购买参数

命令行入口调用 `Sample.main()`。在 [sample.py](sample.py) 的这个方法里找到 `CreateInstancesRequest`，核对以下参数。

| 参数 | 仓库中的值 | 含义 |
| --- | --- | --- |
| `region_id` | `cn-hongkong` | 中国香港 |
| `plan_id` | `swas.s2.c2m1s40b30t1.un` | 套餐 ID |
| `image_id` | `8b798eb927684a08b26bb95da94f5812` | 镜像 ID |
| `period` | `1` | 首次购买 1 个月 |
| `auto_renew` | `True` | 开启到期自动续费 |

可在[阿里云 OpenAPI 门户](https://api.aliyun.com/product/SWAS-OPEN)中选择中国香港，用 `ListPlans` 和 `ListImages` 查询当前可用的套餐和镜像。脚本未指定数量，接口默认创建 1 台。

**运行前请先选好续费方式。** 仓库开启了自动续费，但缺少接口要求的续费周期。请在 `CreateInstancesRequest` 中按需修改。

- 只买一个月，到期不自动续费，把 `auto_renew=True` 改为 `auto_renew=False`。
- 每次自动续费一个月，把这一行替换为 `auto_renew=True, auto_renew_period=1`。

如果自行调用异步方法 `main_async()`，请同步修改该方法里的请求参数。

## 3. 配置访问凭证

建议使用仅授予所需权限的 [RAM 用户 AccessKey](https://help.aliyun.com/zh/ram/user-guide/create-an-accesskey-pair)。创建实例需要 `swas-open:CreateInstances` 权限。不要把真实密钥写进仓库。

`Sample.create_client()` 目前给两个凭证字段传入了空字符串。要使用环境变量，请先将该方法中的 `config = open_api_models.Config(...)` 替换为以下代码，保留后面的 `config.endpoint` 和 `return`。

```python
config = open_api_models.Config(
    access_key_id=os.environ["ALIBABA_CLOUD_ACCESS_KEY_ID"],
    access_key_secret=os.environ["ALIBABA_CLOUD_ACCESS_KEY_SECRET"],
)
```

在执行脚本的环境中设置这两个变量。手动运行时，可以在 Bash 终端中按提示输入，避免把密钥留在命令历史里。

```bash
read -r -p "AccessKey ID: " ALIBABA_CLOUD_ACCESS_KEY_ID
read -r -s -p "AccessKey Secret: " ALIBABA_CLOUD_ACCESS_KEY_SECRET
echo
export ALIBABA_CLOUD_ACCESS_KEY_ID ALIBABA_CLOUD_ACCESS_KEY_SECRET
```

## 4. 选择一种方式下单

**手动执行**时，在已激活虚拟环境的项目目录运行以下命令。脚本没有试运行模式，确认要购买后再执行。

```bash
python sample.py
```

**使用宝塔计划任务**时，新建 Shell 脚本任务，按服务器时区设置执行时间。将下面的路径换成实际路径，并确保任务运行环境也能读取两个凭证变量。终端里设置的变量不会自动传给计划任务。

```bash
/opt/aliyunlightweight24cny/.venv/bin/python /opt/aliyunlightweight24cny/sample.py
```

如果只打算买一台，优先使用一次性任务。若设置了每天执行，购买成功后请立即停用任务，避免再次扣费。

## 5. 确认结果

- **返回 `InstanceIds`** 时，登录阿里云控制台，在中国香港地域核对实例和续费设置。
- **提示无权限或参数错误** 时，核对 RAM 权限、套餐 ID、镜像 ID 和自动续费周期。
- **请求超时或结果不明确** 时，先检查订单和实例列表。脚本不会检查是否已购买，直接重跑可能创建多台实例。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
