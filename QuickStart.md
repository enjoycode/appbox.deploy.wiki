## 开发体验
打开浏览器（建议新版Chrome)，输入http://10.211.55.10:5000/dev/index.html
出现登录界面，输入用户名：Admin，密码：任意（尚未做验证),登录后跳转至框架集成开发环境界面。

### 实体模型（EntityModel对应数据结构)
暂用系统内置的员工模型作为示例（注意：Account成员上有惟一索引）。
![](https://img2018.cnblogs.com/blog/4928/201811/4928-20181126102839617-682106776.png)

### 服务模型（ServiceModel对应业务逻辑）
在左侧模型树内选择Services节点，点击主菜单“New->Service”，弹出新建对话框输入服务名称：EmpService后点击OK,然后从左侧模型树内展开并选择新建的EmpService,出现服务模型编辑界面,输入以下示例服务代码：
注意：服务代码编辑时有智能提示，在IDE底部的"Problems"会提示代码错误
![](https://img2018.cnblogs.com/blog/4928/201811/4928-20181126102914849-675134495.png)

``` csharp
using System;
using System.Threading.Tasks;

namespace sys.ServiceLogic
{
	public class EmpService
	{
        public async Task<Entities.Emploee[]> GetAll(string name)
        {
            var q = new TableScan<Entities.Emploee>();
            if (!string.IsNullOrEmpty(name))
                q.Filter(t => t.Name == name);
            return await q.ToListAsync();
        }
	}
}
```
点击主菜单“Save”保存，并点击主菜单“Publish”弹出发布对话框，点击Ok将变更的模型发布至运行时。此时框架会将虚拟的业务逻辑代码编译转换为运行时代码，并由运行时容器管理。

### 视图模型（ViewModel对应用户界面）
在左侧模型树内选择Views节点，点击主菜单“New->View"，弹出新建对话框输入视衅名称：EmpList后点击OK,然后从左侧模型树内展开并选择新建的EmpList，出现视图模型编辑界面，输入以下示例代码：
注意：视图模型包括模版(Template)、脚本(Script)及样式(Style)代码，另点击"Preview"可展开实时预览界面
#### 模版示例代码：
``` html
<div>
	<e-button-group>
		<e-button type="primary" icon="fas fa-plus-circle"> 新建</e-button>
		<e-button type="primary" icon="fas fa-search" @click="loadData"> 查找</e-button>
	</e-button-group>
	<e-input v-model="qname" placeholder="查询关键词" icon="search" style="width:150px" size="small">
	</e-input>

	<e-table :data="emps" border highlight-current-row>
		<e-table-column prop="Name" label="名称" width="220">
		</e-table-column>
		<e-table-column prop="Account" label="帐号">
		</e-table-column>
	</e-table>
</div>
```
#### 脚本示例代码
``` typescript
@Component
export default class EmpList extends Vue {
    qname: string //查询关键词
    emps = [] //员工列表

    // 调用服务加载员工列表
    loadData() {
        this.$channel.invoke('sys.EmpService.GetAll', [this.qname])
            .then(res => {
                this.emps = res
            }).catch(err => {
                this.$message.error('加载失败')
            })
    }
}
```
此时在预览界面点击“查找”按钮，即可看到列表结果，在“查询关键词”输入“Admin“即可过滤。
![](https://img2018.cnblogs.com/blog/4928/201811/4928-20181126102940492-141065291.png)