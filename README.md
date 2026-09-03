<html lang="zh-CN">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>T12综合资源导航中心</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft YaHei", sans-serif;
        }
        body {
            background-color: #ffffff;
            color: #1e1e1e;
            padding: 20px 20px 40px;
            max-width: 1200px;
            margin: 0 auto;
        }
        h1 {
            text-align: center;
            margin-bottom: 30px;
            color: #1677ff;
            letter-spacing: 2px;
        }
        .category-wrap {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 24px;
            margin-bottom: 30px;
        }
        .category-card {
            background: #f5f7fa;
            border-radius: 14px;
            padding: 28px 20px;
            cursor: pointer;
            border: 1px solid #d9dde6;
            transition: all 0.25s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
        }
        .category-card:hover {
            border-color: #1677ff;
            transform: translateY(-4px);
            box-shadow: 0 8px 24px rgba(22, 119, 255, 0.15);
        }
        .card-icon {
            font-size: 42px;
            margin-bottom: 16px;
            order: 1;
        }
        .card-title {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 8px;
            order: 2;
            color: #1e1e1e;
        }
        .card-desc {
            color: #5a6a7e;
            font-size: 14px;
            order: 3;
        }
        .site-panel {
            background: #f5f7fa;
            border-radius: 14px;
            padding: 24px;
            margin-top: 16px;
            border: 1px solid #d9dde6;
            display: none; /* 默认全部隐藏 */
        }
        .site-panel.active {
            display: block;
        }
        .back-home-btn{
            display:inline-block;
            padding:8px 16px;
            background:#1677ff;
            color:#fff;
            text-decoration:none;
            border-radius:8px;
            margin-bottom:16px;
        }
        .back-home-btn:hover{
            background:#0e5fdd;
        }
        .panel-title {
            font-size: 16px;
            color: #1677ff;
            margin-bottom: 18px;
            padding-bottom: 10px;
            border-bottom: 1px solid #d9dde6;
        }
        .site-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 12px;
        }
        .site-item a {
            display: block;
            padding: 10px 14px;
            background: #eef0f4;
            border-radius: 8px;
            color: #1e1e1e;
            text-decoration: none;
            transition: 0.2s;
            font-size: 14px;
        }
        .site-item a:hover {
            background: #1677ff;
            color: #ffffff;
        }
        .footer-info {
            margin-top: 40px;
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #d9dde6;
            color: #6a7a8e;
            font-size: 15px;
        }
        .footer-info a {
            color: #1677ff;
            text-decoration: none;
        }
        .footer-info a:hover {
            text-decoration: underline;
        }
        /* 响应式 */
        @media (max-width: 768px) {
            body {
                padding: 16px 12px 30px;
            }
            .category-wrap {
                grid-template-columns: repeat(2, 1fr);
                gap: 16px;
            }
        }
        @media (max-width: 480px) {
            .category-wrap {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <h1>T12综合资源导航中心</h1>
    <!--首页卡片区域-->
    <div class="category-wrap">
        <div class="category-card" data-target="recruit">
            <div class="card-icon">💼</div>
            <div class="card-title">招聘网站</div>
            <div class="card-desc">求职、公考、实习、职场人脉平台</div>
        </div>
        <div class="category-card" data-target="ai">
            <div class="card-icon">🤖</div>
            <div class="card-title">AI工具网站</div>
            <div class="card-desc">文心、豆包、即梦、绘图生成AI平台</div>
        </div>
        <div class="category-card" data-target="work">
            <div class="card-icon">📋</div>
            <div class="card-title">政务工作网站</div>
            <div class="card-desc">质检、环保、法律、信用、官方政务入口</div>
        </div>
        <div class="category-card" data-target="soft">
            <div class="card-icon">💻</div>
            <div class="card-title">软件素材网站</div>
            <div class="card-desc">3D模型、设计图库、PPT、视频素材站</div>
        </div>
        <div class="category-card" data-target="tool">
            <div class="card-icon">🛠️</div>
            <div class="card-title">在线工具站</div>
            <div class="card-desc">转换、压缩、加密、办公工具</div>
        </div>
        <div class="category-card" data-target="edu">
            <div class="card-icon">📚</div>
            <div class="card-title">学习教育类</div>
            <div class="card-desc">慕课、中小学、考研、自学平台</div>
        </div>
    </div>

    <!-- 招聘面板 -->
    <div class="site-panel" id="recruit">
        <a class="back-home-btn" href="javascript:goHome()">← 返回首页</a>
        <div class="panel-title">招聘求职站点列表</div>
        <div class="site-list">
            <div class="site-item"><a href="https://www.zhipin.com/" target="_blank" rel="noopener noreferrer">BOSS直聘</a></div>
            <div class="site-item"><a href="https://www.51job.com/" target="_blank" rel="noopener noreferrer">前程无忧</a></div>
            <div class="site-item"><a href="https://www.zhaopin.com/" target="_blank" rel="noopener noreferrer">智联招聘</a></div>
            <div class="site-item"><a href="https://www.liepin.com/" target="_blank" rel="noopener noreferrer">猎聘网</a></div>
            <div class="site-item"><a href="https://www.job5156.com/" target="_blank" rel="noopener noreferrer">智通直聘</a></div>
            <div class="site-item"><a href="https://maimai.cn/" target="_blank" rel="noopener noreferrer">脉脉</a></div>
            <div class="site-item"><a href="https://www.yupao.com/" target="_blank" rel="noopener noreferrer">鱼泡直聘</a></div>
            <div class="site-item"><a href="http://bm.scs.gov.cn/pp/gkweb/core/web/ui/business/home/gkhome.html" target="_blank" rel="noopener noreferrer">国家公务员局</a></div>
            <div class="site-item"><a href="https://www.gongkaoleida.com/" target="_blank" rel="noopener noreferrer">公考雷达</a></div>
            <div class="site-item"><a href="https://www.shixi.com/" target="_blank" rel="noopener noreferrer">实习僧</a></div>
            <div class="site-item"><a href="https://www.yingjiesheng.com/" target="_blank" rel="noopener noreferrer">应届生求职网</a></div>
            <div class="site-item"><a href="https://davy091026.github.io/davy/" target="_blank" rel="noopener noreferrer">T12职业优势测评系统</a></div>
        </div>
    </div>
    <!-- AI面板 -->
    <div class="site-panel" id="ai">
        <a class="back-home-btn" href="javascript:goHome()">← 返回首页</a>
        <div class="panel-title">AI工具站点列表</div>
        <div class="site-list">
            <div class="site-item"><a href="https://www.baidu.com/" target="_blank" rel="noopener noreferrer">百度</a></div>
            <div class="site-item"><a href="https://www.doubao.com/" target="_blank" rel="noopener noreferrer">豆包</a></div>
            <div class="site-item"><a href="https://qianwen.aliyun.com/" target="_blank" rel="noopener noreferrer">千问/通义万象</a></div>
            <div class="site-item"><a href="https://www.deepseek.com/" target="_blank" rel="noopener noreferrer">DeepSeek</a></div>
            <div class="site-item"><a href="https://chat.baidu.com/?enter_type=yiyan_site" target="_blank" rel="noopener noreferrer">文心</a></div>
            <div class="site-item"><a href="https://kimi.moonshot.cn/" target="_blank" rel="noopener noreferrer">KIMI</a></div>
            <div class="site-item"><a href="https://yuanbao.tencent.com/" target="_blank" rel="noopener noreferrer">元宝</a></div>
            <div class="site-item"><a href="https://jimeng.jianying.com/ai-tool/home/" target="_blank" rel="noopener noreferrer">即梦</a></div>
            <div class="site-item"><a href="https://www.workbuddy.cn/app" target="_blank" rel="noopener noreferrer">WorkBuddy</a></div>
            <div class="site-item"><a href="https://www.zhipuai.cn/" target="_blank" rel="noopener noreferrer">智谱清言</a></div>
            <div class="site-item"><a href="https://www.canva.cn/" target="_blank" rel="noopener noreferrer">Canva可画</a></div>
            <div class="site-item"><a href="https://metaso.cn/" target="_blank" rel="noopener noreferrer">秘塔</a></div>
            <div class="site-item"><a href="https://www.kimi.com/" target="_blank" rel="noopener noreferrer">kimi</a></div>
            <div class="site-item"><a href="https://chatglm.cn/main/alltoolsdetail?lang=zh" target="_blank" rel="noopener noreferrer">智谱清言</a></div>
            <div class="site-item"><a href="https://ima.qq.com/" target="_blank" rel="noopener noreferrer">ima</a></div>
            <div class="site-item"><a href="https://work.trae.cn/" target="_blank" rel="noopener noreferrer">TRAE</a></div>
        </div>
    </div>
    <!-- 政务面板 -->
    <div class="site-panel" id="work">
        <a class="back-home-btn" href="javascript:goHome()">← 返回首页</a>
        <div class="panel-title">政务/工作查询站点列表</div>
        <div class="site-list">
            <div class="site-item"><a href="https://www.sise.org.cn/" target="_blank" rel="noopener noreferrer">深圳质检院</a></div>
            <div class="site-item"><a href="https://meeb.sz.gov.cn/" target="_blank" rel="noopener noreferrer">深圳环保局</a></div>
            <div class="site-item"><a href="https://wenshu.court.gov.cn/" target="_blank" rel="noopener noreferrer">中国裁判文书网</a></div>
            <div class="site-item"><a href="https://cjdh.court.gov.cn/" target="_blank" rel="noopener noreferrer">微法院</a></div>
            <div class="site-item"><a href="https://www.chsi.com.cn/xlcx/index.jsp" target="_blank" rel="noopener noreferrer">学信网</a></div>
            <div class="site-item"><a href="https://www.creditchina.gov.cn/" target="_blank" rel="noopener noreferrer">中国信用网</a></div>
            <div class="site-item"><a href="https://gjzwfw.www.gov.cn/" target="_blank" rel="noopener noreferrer">国家政务服务平台</a></div>
            <div class="site-item"><a href="https://etax.chinatax.gov.cn/" target="_blank" rel="noopener noreferrer">个人所得税网页端</a></div>
            <div class="site-item"><a href="https://sbj.cnipa.gov.cn/sbj/index.html" target="_blank" rel="noopener noreferrer">国家知识产权局</a></div>
            <div class="site-item"><a href="https://cnse.samr.gov.cn/info-pub/pub" target="_blank" rel="noopener noreferrer">特种设备公示平台</a></div>
            <div class="site-item"><a href="https://www.gdzwfw.gov.cn/" target="_blank" rel="noopener noreferrer">广东政务服务网</a></div>
            <div class="site-item"><a href="https://www.cnca.gov.cn/" target="_blank" rel="noopener noreferrer">国家认监委官网</a></div>
            <div class="site-item"><a href="https://cx.cnca.cn/" target="_blank" rel="noopener noreferrer">全国认证认可信息公共服务平台</a></div>
        </div>
    </div>
    <!-- 软件素材面板 -->
    <div class="site-panel" id="soft">
        <a class="back-home-btn" href="javascript:goHome()">← 返回首页</a>
        <div class="panel-title">软件&3D/设计素材站点列表</div>
        <div class="site-list">
            <div class="site-item"><a href="https://www.3d66.com/" target="_blank" rel="noopener noreferrer">3D溜溜</a></div>
            <div class="site-item"><a href="https://www.5071211.com/pc/soft" target="_blank" rel="noopener noreferrer">绿软</a></div>
            <div class="site-item"><a href="https://www.ruancang.net/" target="_blank" rel="noopener noreferrer">软仓</a></div>
            <div class="site-item"><a href="https://www.zcool.com/" target="_blank" rel="noopener noreferrer">站酷</a></div>
            <div class="site-item"><a href="https://pixabay.com/" target="_blank" rel="noopener noreferrer">Pixabay免费图库</a></div>
            <div class="site-item"><a href="https://www.iconfont.cn/" target="_blank" rel="noopener noreferrer">阿里Iconfont图标</a></div>
            <div class="site-item"><a href="https://aijjt.com/" target="_blank" rel="noopener noreferrer">吾道PPT模板</a></div>
            <div class="site-item"><a href="https://www.vjshi.com/" target="_blank" rel="noopener noreferrer">光厂视频素材</a></div>
        </div>
    </div>
    <!-- 在线工具面板 -->
    <div class="site-panel" id="tool">
        <a class="back-home-btn" href="javascript:goHome()">← 返回首页</a>
        <div class="panel-title">在线工具站点列表</div>
        <div class="site-list">
            <div class="site-item"><a href="https://adzhp.cc/" target="_blank" rel="noopener noreferrer">爱达</a></div>
            <div class="site-item"><a href="https://www.jyshare.com/" target="_blank" rel="noopener noreferrer">菜鸟工具</a></div>
            <div class="site-item"><a href="https://www.ruandaxia.com/" target="_blank" rel="noopener noreferrer">软大侠</a></div>
            <div class="site-item"><a href="https://www.toolfk.com/?utm_source=web.fly63.com/" target="_blank" rel="noopener noreferrer">TOOLFK</a></div>
            <div class="site-item"><a href="https://www.datatool.vip/" target="_blank" rel="noopener noreferrer">DATATOOL</a></div>
            <div class="site-item"><a href="https://video2ppt.com/zh/ppt-to-video" target="_blank" rel="noopener noreferrer">PPT转视频</a></div>
            <div class="site-item"><a href="https://robinmoisson.github.io/staticrypt/" target="_blank" rel="noopener noreferrer">Staticrypt加密</a></div>
            <div class="site-item"><a href="https://ilovepdf.com/" target="_blank" rel="noopener noreferrer">iLovePDF</a></div>
            <div class="site-item"><a href="https://tinypng.com/" target="_blank" rel="noopener noreferrer">TinyPNG图片压缩</a></div>
            <div class="site-item"><a href="https://cloudconvert.com/" target="_blank" rel="noopener noreferrer">CloudConvert格式转换</a></div>
            <div class="site-item"><a href="https://cli.im/" target="_blank" rel="noopener noreferrer">草料二维码</a></div>
            <div class="site-item"><a href="https://gaoding.com/" target="_blank" rel="noopener noreferrer">创客贴</a></div>
            <div class="site-item"><a href="https://www.tukuppt.com/" target="_blank" rel="noopener noreferrer">熊猫办公</a></div>
            <div class="site-item"><a href="https://smallpdf.com/cn" target="_blank" rel="noopener noreferrer">SmallPDF</a></div>
            <div class="site-item"><a href="https://github.com/" target="_blank" rel="noopener noreferrer">GitHUB</a></div>
        </div>
    </div>
    <!-- 学习教育面板 -->
    <div class="site-panel" id="edu">
        <a class="back-home-btn" href="javascript:goHome()">← 返回首页</a>
        <div class="panel-title">学习教育平台列表</div>
        <div class="site-list">
            <div class="site-item"><a href="https://www.icourse163.org/" target="_blank" rel="noopener noreferrer">中国大学MOOC</a></div>
            <div class="site-item"><a href="https://higher.smartedu.cn/" target="_blank" rel="noopener noreferrer">国家高等教育智慧平台</a></div>
            <div class="site-item"><a href="https://basic.smartedu.cn/" target="_blank" rel="noopener noreferrer">国家中小学智慧平台</a></div>
            <div class="site-item"><a href="https://www.xuetangx.com/" target="_blank" rel="noopener noreferrer">学堂在线</a></div>
            <div class="site-item"><a href="https://www.imooc.com/" target="_blank" rel="noopener noreferrer">慕课网</a></div>
            <div class="site-item"><a href="https://yz.chsi.com.cn/" target="_blank" rel="noopener noreferrer">研招网</a></div>
            <div class="site-item"><a href="http://ntce.neea.edu.cn" target="_blank" rel="noopener noreferrer">中小学教资网</a></div>
            <div class="site-item"><a href="https://le.ouchn.cn/" target="_blank" rel="noopener noreferrer">国家终身教育平台</a></div>
            <div class="site-item"><a href="http://open.nlc.cn/" target="_blank" rel="noopener noreferrer">国图公开课</a></div>
            <div class="site-item"><a href="https://www.bilibili.com/" target="_blank" rel="noopener noreferrer">B站学习区</a></div>
            <div class="site-item"><a href="https://www.pep.com.cn/" target="_blank" rel="noopener noreferrer">人教社官网</a></div>
            <div class="site-item"><a href="https://erya.mooc.chaoxing.com/" target="_blank" rel="noopener noreferrer">超星尔雅</a></div>
        </div>
    </div>

    <div class="footer-info">
        T12设计人综合资源导航中心：DAVY<a href="javascript:openDouyin();"> 抖音号（d190564680）</a>
    </div>

    <script>
        const categoryWrap = document.querySelector('.category-wrap');
        const panels = document.querySelectorAll('.site-panel');
        const cards = document.querySelectorAll('.category-card');

        //打开分类页面
        function openPage(targetId){
            //隐藏卡片区域
            categoryWrap.style.display = 'none';
            //隐藏全部面板
            panels.forEach(p=>p.classList.remove('active'));
            //激活目标面板
            document.getElementById(targetId).classList.add('active');
            //添加历史记录，浏览器返回按钮可用
            history.pushState({page:targetId}, '', '#'+targetId);
        }
        //返回首页
        function goHome(){
            categoryWrap.style.display = 'grid';
            panels.forEach(p=>p.classList.remove('active'));
            history.pushState({page:'home'}, '', window.location.pathname);
        }
        //监听浏览器回退/前进按钮
        window.addEventListener('popstate',function(e){
            if(!e.state || e.state.page === 'home'){
                categoryWrap.style.display = 'grid';
                panels.forEach(p=>p.classList.remove('active'));
            }else{
                categoryWrap.style.display = 'none';
                panels.forEach(p=>p.classList.remove('active'));
                document.getElementById(e.state.page).classList.add('active');
            }
        })
        //卡片点击事件
        cards.forEach(card=>{
            card.onclick = function(){
                const targetId = this.getAttribute('data-target');
                openPage(targetId);
            }
        })

        //抖音跳转
        function openDouyin() {
            var appUrl = "snssdk1128://user/profile/d190564680";
            var webUrl = "https://v.douyin.com/d190564680";
            window.location.href = appUrl;
            setTimeout(function() {
                window.location.href = webUrl;
            }, 2000);
        }
    </script>
</body>
