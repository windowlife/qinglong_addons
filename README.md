# Qinglong Add-ons

Home Assistant OS 青龙应用仓库。Supervisor 直接拉取青龙项目发布的
`docker.io/whyour/qinglong:<版本>`，无需在 HAOS 本机构建或自己发布镜像。

## 安装

1. 创建公开仓库 `windowlife/Qinglong_addons`。把压缩包解压后的文件与文件夹
   提交到仓库根目录，保留 `.github` 隐藏目录。
2. HA → 设置 → 应用 → 应用商店 → 右上角 ⋮ → 仓库，
   添加 `https://github.com/windowlife/Qinglong_addons`。
3. 选择「青龙面板（官方镜像）」，安装并启动。点「打开网页界面」，
   或在局域网访问 `http://HA的IP:5700/`。若端口已占用，在应用的网络配置中改宿主端口。
4. 到 GitHub Actions 手动运行一次「同步青龙官方版本」。以后每天北京时间 08:23
   检查最新正式 Release。只有 Docker Hub 上同版本镜像已包含 amd64 和 arm64，
   才提交 `qinglong/config.json` 中的版本号。HA 的应用升级仍可手动选择。

如果仓库名不同，把上面的地址及 `repository.json` 内的地址换成实际仓库地址。

## 数据和冬瓜 HAOS

- 应用私有持久化数据映射到官方镜像的 `/ql/data`，备份时选择本青龙应用。
- 原冬瓜应用与本应用来自不同仓库，应用标识和数据目录不同。新装不会自动找回原任务、
  环境变量或脚本。需要从卸载前的备份恢复或迁移青龙数据。
- 本仓库声明的是 Docker Hub 官方镜像地址。若系统把所有 Docker Hub 请求转到
  国内镜像仓库，仍受该系统镜像设置影响。遇到失败请以 Supervisor 日志里实际
  拉取的镜像为准。
- 其他 HAOS 应用如通过容器主机名访问青龙，迁移后要检查是否仍用了原仓库的主机名；
  局域网客户端可继续用 HA 主机 IP 和实际映射的端口。
