# 上市公司年报爬取 & PDF转TXT工具

批量爬取上市公司年报PDF，自动转换为TXT文本，支持多进程、批量年份处理。

## 使用说明
直接修改代码中 `if __name__ == '__main__':` 下方的配置参数即可运行。

```python
if __name__ == '__main__':
    # ====================== 核心参数配置 ======================
    DELETE_PDF = True       # True=转换后删除PDF，False=保留PDF
    BATCH_MODE = True       # True=批量处理多个年份，False=只处理单个年份
    
    # 批量年份配置（主要修改地方）
    START_YEAR = 2013       # 起始年份
    END_YEAR = 2024         # 结束年份
    
    # 单个年份配置
    SINGLE_YEAR = 2023      # 仅爬取该年份
    
    # 基础配置（一般不用改）
    EXCEL_FILE = "年报链接_{year}.xlsx"
    MAX_RETRIES = 3         # 下载失败重试次数
    TIMEOUT = 15            # 请求超时时间
    PROCESSES = None        # 多进程数量（自动分配）
    # ==========================================================
```
此外，在控制多进程处理时根据电脑cpu核的数目修改run函数部分对应的代码即可：
```python
worker_count = self.config.processes or min(cpu_count() - 8, len(tasks)) # 其中cpu_count() - num, num为你要保留的cpu核数目
