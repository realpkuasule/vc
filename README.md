<h1>vc 版本保存工具</h1>
<p>每次保存都会产生一份带标签的提交。标签可以帮助你找到某次修改前的状态。</p>

<h2>查看已有快照</h2>
<ol>
  <li>运行 <code>./vc list</code>。</li>
  <li>找到目标标签。</li>
  <li>运行 <code>./vc show 标签名</code> 核对内容。</li>
</ol>

<p>保存命令会收集当前改动。先排除敏感文件。恢复版本前请保留尚未提交的工作。</p>

<p><a href="vc.sh">主要命令</a> · <a href="install.sh">安装脚本</a> · <a href="https://github.com/realpkuasule/vc/blob/fd3243616d2ee31beea50f904a7994e6791514b5/README.md">原版说明（含更多细节）</a></p>
