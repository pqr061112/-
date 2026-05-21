<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>Web前端开发实践2 - 全部任务</title>
<script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
<style>
  *{box-sizing:border-box;margin:0;padding:0;}
  body{padding:20px;font-family:"微软雅黑";}
  .nav{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:20px;}
  .nav button{padding:6px 10px;cursor:pointer;}
  .nav button.active{background:#222;color:#fff;}
  .box{border:1px solid #ccc;padding:15px;min-height:400px;}
  .task{display:none;}
  .task.active{display:block;}
  input,select{padding:4px;margin:4px 0;}
  button{padding:4px 8px;margin:4px 0;}
  .red{color:red;}
  table{border-collapse:collapse;margin:10px 0;}
  th,td{border:1px solid #999;padding:6px;}
</style>
</head>
<body>
<h2>Web前端开发实践2 - 全部任务</h2>

<div class="nav">
  <button class="active" data-id="t1">1.计算器</button>
  <button data-id="t2">2.省市级联JSON</button>
  <button data-id="t3">3.注册验证</button>
  <button data-id="t4">4.购物车节点</button>
  <button data-id="t5">5.Vue时钟</button>
  <button data-id="t6">6.成绩表</button>
  <button data-id="t7">7.留言板</button>
  <button data-id="t8">8.学生管理</button>
  <button data-id="t9">9.工资表</button>
  <button data-id="t10">10.Vue注册页</button>
  <button data-id="t11">11.Vue登录页</button>
</div>

<div class="box">
  <!-- 任务1：计算器 -->
  <div id="t1" class="task active">
    <h3>任务1：计算器（JS）</h3>
    <input id="txt" style="width:220px;padding:6px;" readonly>
    <div>
      <button onclick="Clear()">AC</button>
      <button onclick="TNumber(7)">7</button>
      <button onclick="TNumber(8)">8</button>
      <button onclick="TNumber(9)">9</button>
      <button onclick="TNumber('/')">/</button>
    </div>
    <div>
      <button onclick="TNumber(4)">4</button>
      <button onclick="TNumber(5)">5</button>
      <button onclick="TNumber(6)">6</button>
      <button onclick="TNumber('*')">*</button>
    </div>
    <div>
      <button onclick="TNumber(1)">1</button>
      <button onclick="TNumber(2)">2</button>
      <button onclick="TNumber(3)">3</button>
      <button onclick="TNumber('-')">-</button>
    </div>
    <div>
      <button onclick="TNumber(0)">0</button>
      <button onclick="TNumber('.')">.</button>
      <button onclick="TNumber('%')">%</button>
      <button onclick="Calculator()">=</button>
    </div>
  </div>

  <!-- 任务2：省市级联JSON -->
  <div id="t2" class="task">
    <h3>任务2：省市级联（JSON）</h3>
    <div>
      省份：
      <select id="province" onchange="loadCity()">
        <option>--请选择--</option>
      </select>
    </div>
    <div>
      城市：
      <select id="city">
        <option>--请选择--</option>
      </select>
    </div>
  </div>

  <!-- 任务3：注册验证 -->
  <div id="t3" class="task">
    <h3>任务3：注册验证</h3>
    <form onsubmit="return checkAll()">
      <div>
        用户名：<input id="user">
        <span id="userId" class="red"></span>
      </div>
      <div>
        密码：<input type="password" id="pwd">
        <span id="pwdId" class="red"></span>
      </div>
      <div>
        确认密码：<input type="password" id="repwd">
        <span id="repwdId" class="red"></span>
      </div>
      <div>
        性别：
        <input type="radio" name="sex" value="男">男
        <input type="radio" name="sex" value="女">女
        <span id="sexId" class="red"></span>
      </div>
      <div>
        邮箱：<input id="email">
        <span id="emailId" class="red"></span>
      </div>
      <button>提交注册</button>
    </form>
  </div>

  <!-- 任务4：购物车节点 -->
  <div id="t4" class="task">
    <h3>任务4：购物车节点</h3>
    <table>
      <tr>
        <th>商品</th><th>单价</th><th>数量</th><th>小计</th><th>操作</th>
      </tr>
      <tr>
        <td>苹果</td>
        <td>10</td>
        <td>
          <button onclick="subNum(this)">-</button>
          <input name="num" value="1" style="width:40px" onchange="calcSub(this)">
          <button onclick="addNum(this)">+</button>
        </td>
        <td name="sub">10</td>
        <td>
          <button onclick="delRow(this)">删除</button>
        </td>
      </tr>
    </table>
    <div>
      <button onclick="closeCart()">关闭</button>
      <button onclick="settle()">结算</button>
    </div>
  </div>

  <!-- 任务5：Vue时钟 -->
  <div id="t5" class="task">
    <div id="app5">
      <h3>任务5：Vue时钟</h3>
      <div>{{dateStr}}</div>
      <div style="font-size:24px;">{{timeStr}}</div>
    </div>
  </div>

  <!-- 任务6：Vue成绩表 -->
  <div id="t6" class="task">
    <div id="app6">
      <h3>任务6：Vue成绩表</h3>
      <div>姓名：{{name}} 性别：{{sex}} 年龄：{{age}}</div>
      <table>
        <tr>
          <th>学期</th><th>数学</th><th>物理</th><th>化学</th><th>英语</th><th>计算机</th><th>总分</th>
        </tr>
        <tr v-for="(g,i) in grades" :key="i">
          <td>{{g.term}}</td>
          <td>{{g.scores.math}}</td>
          <td>{{g.scores.physics}}</td>
          <td>{{g.scores.chemistry}}</td>
          <td>{{g.scores.english}}</td>
          <td>{{g.scores.computer}}</td>
          <td>{{total(g.scores)}}</td>
        </tr>
      </table>
    </div>
  </div>

  <!-- 任务7：Vue留言板 -->
  <div id="t7" class="task">
    <div id="app7">
      <h3>任务7：Vue留言板</h3>
      <div>
        姓名：<input v-model="name">
      </div>
      <div>
        标题：<input v-model="title">
      </div>
      <div>
        内容：<textarea v-model="content"></textarea>
      </div>
      <button @click="addMsg">填写留言</button>
      <h4>已有留言</h4>
      <div v-for="(m,i) in msgs" :key="i" style="border:1px solid #ccc;padding:8px;margin:4px 0;">
        <div>标题：{{m.title}}</div>
        <div>用户名：{{m.name}}</div>
        <div>内容：{{m.content}}</div>
      </div>
    </div>
  </div>

  <!-- 任务8：Vue学生管理 -->
  <div id="t8" class="task">
    <div id="app8">
      <h3>任务8：Vue学生管理系统</h3>
      <div>
        姓名：<input v-model="newStudent.name">
        年龄：<input v-model.number="newStudent.age">
        性别：
        <select v-model="newStudent.sex">
          <option>男</option>
          <option>女</option>
        </select>
        <button @click="creatNewstudent">创建新用户</button>
      </div>
      <div>
        <button @click="avg">显示平均年龄</button>
        <button @click="sortedStudents">按年龄升序</button>
      </div>
      <div>
        搜索：<input v-model="search">
        <button @click="filteredStudents">搜索</button>
      </div>
      <table>
        <tr>
          <th>姓名</th><th>年龄</th><th>性别</th><th>操作</th>
        </tr>
        <tr v-for="(item, index) in showStudents" :key="index">
          <td>{{item.name}}</td>
          <td>{{item.age}}</td>
          <td>{{item.sex}}</td>
          <td>
            <button @click="changeStudent(index)">修改</button>
            <button @click="deleteStudent(index)">删除</button>
          </td>
        </tr>
      </table>
      <div v-if="popshow" style="border:1px solid #ccc;padding:10px;display:inline-block;">
        <div>姓名：<input v-model="changestu"></div>
        <button @click="changed">修改</button>
        <button @click="closed">关闭</button>
      </div>
    </div>
  </div>

  <!-- 任务9：Vue工资表 -->
  <div id="t9" class="task">
    <div id="app9">
      <h3>任务9：Vue工资表</h3>
      <table>
        <tr>
          <th>姓名</th><th>月度收入</th><th>专项扣除</th><th>个税</th><th>实发工资</th>
        </tr>
        <tr v-for="item in staffList" :key="item.name">
          <td>{{item.name}}</td>
          <td>{{item.income}}</td>
          <td>{{item.insurance}}</td>
          <td>{{item.tax}}</td>
          <td>{{item.realWage}}</td>
        </tr>
      </table>
    </div>
  </div>

  <!-- 任务10：Vue注册页 -->
  <div id="t10" class="task">
    <div id="app10">
      <h3>任务10：Vue注册页</h3>
      <div style="display:flex;gap:20px;">
        <div>
          <div>姓名：<input v-model="form.name"></div>
          <div>身高：<input v-model="form.height"></div>
          <div>体重：<input v-model="form.weight"></div>
          <div>性别：
            <input type="radio" v-model="form.sex" value="男">男
            <input type="radio" v-model="form.sex" value="女">女
          </div>
          <div>爱好：
            <input type="checkbox" v-model="form.hobby" value="篮球">篮球
            <input type="checkbox" v-model="form.hobby" value="跑步">跑步
            <input type="checkbox" v-model="form.hobby" value="游泳">游泳
          </div>
          <div>城市：
            <select v-model="form.city">
              <option>北京</option>
              <option>上海</option>
              <option>广州</option>
            </select>
          </div>
        </div>
        <div>
          <h4>您输入的信息：</h4>
          <div>姓名：{{form.name}}</div>
          <div>身高：{{form.height}}</div>
          <div>体重：{{form.weight}}</div>
          <div>性别：{{form.sex}}</div>
          <div>爱好：{{form.hobby.join(',')}}</div>
          <div>城市：{{form.city}}</div>
        </div>
      </div>
    </div>
  </div>

  <!-- 任务11：Vue登录页 -->
  <div id="t11" class="task">
    <div id="app11">
      <h3>任务11：Vue登录页</h3>
      <div>用户名：<input v-model="login.name"></div>
      <div>密码：<input type="password" v-model="login.pwd"></div>
      <button @click="doLogin">登录</button>
      <div>{{msg}}</div>
    </div>
  </div>
</div>

<script>
// 导航切换
document.querySelectorAll('.nav button').forEach(btn=>{
  btn.onclick=function(){
    document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
    this.classList.add('active');
    let id=this.getAttribute('data-id');
    document.querySelectorAll('.task').forEach(t=>t.classList.remove('active'));
    document.getElementById(id).classList.add('active');
  }
});

// ========== 任务1：计算器 ==========
let txt=document.getElementById("txt");
function TNumber(val){txt.value+=val;}
function Clear(){txt.value="";}
function Calculator(){
  try{
    let exp=txt.value.replace(/%/g,"/100");
    let result=eval(exp);
    txt.value=exp+"="+result;
  }catch(e){txt.value="错误";}
}

// ========== 任务2：省市级联JSON ==========
let city=[
  {name:"广东省",info:["广州市","深圳市","东莞市"]},
  {name:"四川省",info:["成都市","德阳市","绵阳市"]},
  {name:"云南省",info:["昆明市","大理市"]},
  {name:"贵州省",info:["贵阳市","遵义市"]}
];
window.onload=function(){
  let pro=document.getElementById("province");
  for(let i=0;i<city.length;i++){
    let opt=document.createElement("option");
    opt.text=city[i].name;
    pro.add(opt);
  }
};
function loadCity(){
  let proIndex=document.getElementById("province").selectedIndex;
  let citySelect=document.getElementById("city");
  citySelect.options.length=1;
  if(proIndex==0)return;
  let cityList=city[proIndex-1].info;
  for(let i=0;i<cityList.length;i++){
    let opt=document.createElement("option");
    opt.text=cityList[i];
    citySelect.add(opt);
  }
}

// ========== 任务3：注册验证 ==========
function checkUser(){
  let user=document.getElementById("user").value.trim();
  let userId=document.getElementById("userId");
  let reg=/^[a-zA-Z0-9_]{4,12}$/;
  if(user===""){userId.innerHTML="用户名不能为空";return false;}
  else if(!reg.test(user)){userId.innerHTML="4-12位字母/数字/下划线";return false;}
  else{userId.innerHTML="";return true;}
}
function checkPwd(){
  let pwd=document.getElementById("pwd").value.trim();
  let pwdId=document.getElementById("pwdId");
  if(pwd.length<6||pwd.length>12){pwdId.innerHTML="密码6-12位";return false;}
  else{pwdId.innerHTML="";return true;}
}
function checkRepwd(){
  let pwd=document.getElementById("pwd").value.trim();
  let repwd=document.getElementById("repwd").value.trim();
  let repwdId=document.getElementById("repwdId");
  if(pwd!==repwd){repwdId.innerHTML="两次密码不一致";return false;}
  else{repwdId.innerHTML="";return true;}
}
function checkSex(){
  let sex=document.getElementsByName("sex");
  let sexId=document.getElementById("sexId");
  for(let i=0;i<sex.length;i++){if(sex[i].checked)return true;}
  sexId.innerHTML="请选择性别";return false;
}
function checkEmail(){
  let email=document.getElementById("email").value.trim();
  let emailId=document.getElementById("emailId");
  let reg=/^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,6}$/;
  if(email===""){emailId.innerHTML="邮箱不能为空";return false;}
  else if(!reg.test(email)){emailId.innerHTML="邮箱格式不正确";return false;}
  else{emailId.innerHTML="";return true;}
}
function checkAll(){
  let isUser=checkUser();
  let isPwd=checkPwd();
  let isRepwd=checkRepwd();
  let isSex=checkSex();
  let isEmail=checkEmail();
  return isUser&&isPwd&&isRepwd&&isSex&&isEmail;
}

// ========== 任务4：购物车节点 ==========
function addNum(btn){
  let inp=btn.previousElementSibling;
  inp.value=parseInt(inp.value)+1;
  calcSub(inp);
}
function subNum(btn){
  let inp=btn.nextElementSibling;
  if(parseInt(inp.value)<=1){alert("不能再减！");return;}
  inp.value=parseInt(inp.value)-1;
  calcSub(inp);
}
function calcSub(inp){
  let tr=inp.closest("tr");
  let price=parseFloat(tr.cells[1].innerText);
  let num=parseInt(inp.value);
  tr.cells[3].innerText=price*num;
}
function delRow(btn){
  if(confirm("确定删除该商品？"))btn.closest("tr").remove();
}
function closeCart(){
  if(confirm("确定关闭购物车？"))document.querySelector("#t4 table").innerHTML=
    `<tr><th>商品</th><th>单价</th><th>数量</th><th>小计</th><th>操作</th></tr>`;
}
function settle(){
  let rows=document.querySelectorAll("#t4 table tr");
  let total=0;
  rows.forEach((r,i)=>{
    if(i>0)total+=parseFloat(r.cells[3].innerText);
  });
  alert("结算成功，总价："+total+"元");
}

// ========== 任务5：Vue时钟 ==========
new Vue({
  el:"#app5",
  data:{dateStr:"",timeStr:""},
  mounted(){
    this.updateTime();
    setInterval(()=>this.updateTime(),1000);
  },
  methods:{
    updateTime(){
      let now=new Date();
      let y=now.getFullYear();
      let m=now.getMonth()+1;
      let d=now.getDate();
      let week=["日","一","二","三","四","五","六"][now.getDay()];
      let h=this.pad(now.getHours());
      let mi=this.pad(now.getMinutes());
      let s=this.pad(now.getSeconds());
      this.dateStr=`${y}年${m}月${d}日 星期${week}`;
      this.timeStr=`${h}:${mi}:${s}`;
    },
    pad(n){return n<10?"0"+n:n;}
  }
});

// ========== 任务6：Vue成绩表 ==========
new Vue({
  el:"#app6",
  data:{
    name:"张无忌",
    sex:"男",
    age:20,
    grades:[
      {term:"第一学期",scores:{math:90,physics:85,chemistry:95,english:86,computer:96}},
      {term:"第二学期",scores:{math:83,physics:90,chemistry:95,english:92,computer:88}}
    ]
  },
  methods:{
    total(s){return s.math+s.physics+s.chemistry+s.english+s.computer;}
  }
});

// ========== 任务7：Vue留言板 ==========
new Vue({
  el:"#app7",
  data:{name:"",title:"",content:"",msgs:[]},
  methods:{
    addMsg(){
      if(!this.name||!this.title||!this.content){alert("请填写完整！");return;}
      this.msgs.push({name:this.name,title:this.title,content:this.content});
      this.name=this.title=this.content="";
    }
  }
});

// ========== 任务8：Vue学生管理 ==========
new Vue({
  el:"#app8",
  data:{
    students:[
      {name:"张三",age:20,sex:"男"},
      {name:"李四",age:22,sex:"男"},
      {name:"王五",age:21,sex:"女"},
      {name:"赵四",age:20,sex:"女"}
    ],
    newStudent:{name:"",age:0,sex:"男"},
    showStudents:[],
    search:"",
    popshow:false,
    changeindex:0,
    changestu:""
  },
  mounted(){this.filteredStudents();},
  methods:{
    creatNewstudent(){
      if(!this.newStudent.name||!this.newStudent.age){alert("请完善信息！");return;}
      this.students.push({
        name:this.newStudent.name,
        age:this.newStudent.age,
        sex:this.newStudent.sex
      });
      this.newStudent={name:"",age:0,sex:"男"};
      this.filteredStudents();
    },
    deleteStudent(index){
      if(confirm("确定删除该学生？")){
        this.students.splice(index,1);
        this.filteredStudents();
      }
    },
    changeStudent(index){
      this.changeindex=index;
      this.changestu=this.students[index].name;
      this.popshow=true;
    },
    changed(){
      this.students[this.changeindex].name=this.changestu;
      this.popshow=false;
      this.filteredStudents();
    },
    closed(){this.popshow=false;},
    avg(){
      let total=this.students.reduce((sum,item)=>sum+item.age,0);
      let average=(total/this.students.length).toFixed(1);
      alert("学生平均年龄："+average);
    },
    sortedStudents(){
      this.students.sort((a,b)=>a.age-b.age);
      this.filteredStudents();
    },
    filteredStudents(){
      if(!this.search){
        this.showStudents=[...this.students];
        return;
      }
      this.showStudents=this.students.filter(item=>item.name.includes(this.search));
    }
  }
});

// ========== 任务9：Vue工资表 ==========
new Vue({
  el:"#app9",
  data:{
    threshold:5000,
    insurance:1000,
    tax:0.03,
    staff:[
      {name:"张无忌",income:6600},
      {name:"令狐冲",income:8000},
      {name:"韦小宝",income:7000}
    ]
  },
  computed:{
    staffList(){
      return this.staff.map(item=>{
        let taxable=item.income-this.threshold-this.insurance;
        taxable=taxable<0?0:taxable;
        let tax=taxable*this.tax;
        let realWage=item.income-this.insurance-tax;
        return{
          name:item.name,
          income:item.income,
          insurance:this.insurance,
          tax:tax.toFixed(0),
          realWage:realWage.toFixed(0)
        };
      });
    }
  }
});

// ========== 任务10：Vue注册页 ==========
new Vue({
  el:"#app10",
  data:{
    form:{
      name:"",
      height:"",
      weight:"",
      sex:"男",
      hobby:[],
      city:"北京"
    }
  }
});

// ========== 任务11：Vue登录页 ==========
new Vue({
  el:"#app11",
  data:{
    login:{name:"admin",pwd:"123456"},
    msg:""
  },
  methods:{
    doLogin(){
      if(this.login.name==="admin"&&this.login.pwd==="123456"){
        this.msg="登录成功！";
      }else{
        this.msg="用户名或密码错误！";
      }
    }
  }
});
</script>
</body>
</html>
