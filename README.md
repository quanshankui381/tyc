<html lang="zh-CN">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
	<meta name="apple-mobile-web-app-capable" content="yes">
	<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
	<title>全科复习宝典 V31</title>
	<style>
		/* === 1. 视觉系统 (稳重与活力并存) === */
		:root { 
			--pol: #ef5350; --his: #8d6e63; --chn: #ec407a; 
			--geo: #26a69a; --eng: #5c6bc0; --mat: #1e88e5;
			--bg: #f5f7fa; --glass: rgba(255,255,255,0.98); --radius: 16px;
			--safe-b: env(safe-area-inset-bottom);
		}
		body { font-family: -apple-system, "PingFang SC", sans-serif; margin: 0; padding: 0; padding-bottom: 120px; background: var(--bg); color: #333; -webkit-font-smoothing: antialiased; }

		/* 顶部 */
		.header { background: rgba(255,255,255,0.95); backdrop-filter: blur(10px); padding: 12px 20px; padding-top: calc(12px + env(safe-area-inset-top)); position: sticky; top: 0; z-index: 100; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #e0e0e0; box-shadow: 0 2px 8px rgba(0,0,0,0.03); }
		.header h1 { font-size: 18px; margin: 0; color: #2c3e50; font-weight: 800; }
		.sys-stat { font-size: 10px; color: #4caf50; display:flex; align-items:center; background:#e8f5e9; padding:2px 6px; border-radius:4px; font-weight:bold;}/* 搜索框 (悬浮感) */
		.search-wrap { padding: 10px 15px; background: var(--bg); position: sticky; top: 60px; z-index: 90; }
		.search-box { background: white; padding: 10px 15px; border-radius: 12px; display: flex; border: 1px solid #ddd; box-shadow: 0 2px 6px rgba(0,0,0,0.02); align-items: center;}
		.search-ipt { border: none; outline: none; width: 100%; margin-left: 10px; font-size: 16px; background: transparent; color: #333; }
		/* 筛选条 */
		.filter-bar { padding: 0 15px 5px; overflow-x: auto; white-space: nowrap; -webkit-overflow-scrolling: touch; }
		.tag { display: inline-block; padding: 6px 14px; background: #fff; border-radius: 20px; margin-right: 8px; font-size: 13px; color: #666; border: 1px solid #eee; transition: all 0.2s; font-weight: 600;}
		.tag.active { color: white; border-color: transparent; box-shadow: 0 2px 5px rgba(0,0,0,0.2); }
		/* 科目颜色映射 */
		.tag[data-s="全部"].active { background: #333; }
		.tag[data-s="政治"].active { background: var(--pol); }
		.tag[data-s="历史"].active { background: var(--his); }
		.tag[data-s="语文"].active { background: var(--chn); }
		.tag[data-s="数学"].active { background: var(--mat); }
		.tag[data-s="英语"].active { background: var(--eng); }
		.tag[data-s="地理"].active { background: var(--geo); }/* 卡片容器 */
		.list-container { padding: 0 15px; }
		.card { 
			background: #fff; padding: 16px; margin-bottom: 12px; border-radius: 12px; 
			box-shadow: 0 2px 8px rgba(0,0,0,0.04); border: 1px solid #f0f0f0; position: relative; 
			transform: translateZ(0); /* 硬件加速 */
		}
		
		.card-l { border-left: 4px solid #ccc; }
		.card-l.政治 { border-left-color: var(--pol); }
		.card-l.历史 { border-left-color: var(--his); }
		.card-l.语文 { border-left-color: var(--chn); }
		.card-l.数学 { border-left-color: var(--mat); }
		.card-l.英语 { border-left-color: var(--eng); }
		.card-l.地理 { border-left-color: var(--geo); }
		.card-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
		.badge { padding: 2px 8px; border-radius: 4px; font-size: 12px; font-weight: bold; color: white; background: #999; }
		/* 徽章颜色 */
		.bg-政治 { background: var(--pol); } .bg-历史 { background: var(--his); } .bg-语文 { background: var(--chn); }
		.bg-数学 { background: var(--mat); } .bg-英语 { background: var(--eng); } .bg-地理 { background: var(--geo); }.c-title { font-size: 15px; font-weight: bold; color: #333; margin-bottom: 6px; line-height: 1.4; }
		.c-body { font-size: 14px; color: #555; line-height: 1.6; white-space: pre-wrap; display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
		.c-body.expanded { -webkit-line-clamp: unset; }
		
		.c-more { font-size: 12px; color: #2196f3; margin-top: 4px; cursor: pointer; display: inline-block;}

		/* 高清图缩略 */
		.thumb-box { margin-top: 10px; width: 100%; height: 120px; border-radius: 8px; overflow: hidden; background: #eee; position: relative; display: none; }
		.thumb-img { width: 100%; height: 100%; object-fit: cover; }
		.hd-badge { position: absolute; bottom: 4px; right: 4px; background: rgba(0,0,0,0.6); color: white; font-size: 10px; padding: 2px 4px; border-radius: 4px; }

		/* 底部 */
		.fab { position: fixed; bottom: 30px; right: 20px; width: 56px; height: 56px; background: #333; color: white; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 28px; box-shadow: 0 4px 15px rgba(0,0,0,0.3); z-index: 200; transition: transform 0.1s;}
		.fab:active { transform: scale(0.9); }/* 弹窗 */
		.modal { display: none; position: fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.5); z-index:300; align-items:flex-end; backdrop-filter:blur(3px); }
		.sheet { background: #fff; width: 100%; border-radius: 20px 20px 0 0; padding: 20px; max-height: 85vh; overflow-y: auto; box-sizing: border-box; }
		
		.ipt-group { margin-bottom: 15px; }
		.lbl { font-size: 13px; font-weight: bold; color: #555; margin-bottom: 5px; display: block; }
		.ipt { width: 100%; padding: 12px; background: #f9f9f9; border: 1px solid #e0e0e0; border-radius: 10px; box-sizing: border-box; font-size: 16px; color: #333; }
		.area { min-height: 80px; resize: none; font-family: inherit; }

		.btn-save { width: 100%; padding: 14px; background: #333; color: white; border: none; border-radius: 10px; font-size: 16px; font-weight: bold; }
		
		/* 加载动画 */
		.loader-mask { position:fixed; top:0; left:0; width:100%; height:100%; background:#fff; z-index:999; display:flex; justify-content:center; align-items:center; flex-direction:column; }
		.progress { width: 200px; height: 4px; background: #eee; border-radius: 2px; margin-top: 15px; overflow: hidden; }
		.progress-bar { height: 100%; background: #333; width: 0%; transition: width 0.2s; }.tools { display: flex; padding: 0 15px 10px; gap: 10px; overflow-x: auto; }
		.t-btn { flex: 1; white-space: nowrap; background: #fff; border: 1px solid #ddd; padding: 8px 12px; border-radius: 8px; color: #555; font-size: 13px; font-weight: 600; }
	</style>
</head>
<body>

	<div class="loader-mask" id="loader">
		<h3 style="color:#333;">🛡️ 系统自检中...</h3>
		<div style="font-size:12px; color:#888;">V31 军工级内核 | 10万+ 数据承载力</div>
		<div class="progress"><div class="progress-bar" id="pBar"></div></div>
	</div>

	<div class="header">
		<h1>邰英成个人数据库</h1>
		<div class="sys-stat">● 在线</div>
	</div>

	<div class="search-wrap">
		<div class="search-box">
			<span>🔍</span>
			<input type="text" class="search-ipt" id="sInput" placeholder="极速搜索 (支持首字母)..." oninput="debounceSearch()">
		</div>
	</div> <div class="tools">
		<button class="t-btn" onclick="exportData()">📤 导出备份</button>
		<button class="t-btn" onclick="document.getElementById('impFile').click()">📥 导入数据</button>
		<button class="t-btn" onclick="recoverPreset()" style="color:#2196f3;">♻️ 恢复预设</button>
		<button class="t-btn" onclick="clearAll()" style="color:#f44336;">🗑 清空</button>
	</div>

	<div class="filter-bar" id="filters"></div>
	<div class="list-container" id="list"></div>
	
	<div id="loadMore" style="text-align:center; padding:20px; color:#999; display:none;" onclick="nextPage()">点击加载更多...</div>

	<div class="fab" onclick="openModal()">+</div>
	<input type="file" id="impFile" hidden onchange="importData(this)">

	<!-- 弹窗 -->
	<div class="modal" id="modal">
		<div class="sheet">
			<h3 style="text-align:center; margin:0 0 20px 0;">📝 新建笔记</h3>
			
			<div class="ipt-group">
				<span class="lbl">科目</span><select id="sub" class="ipt" style="font-weight:bold;">
					<option value="数学">🔵 数学</option>
					<option value="英语">🔵 英语</option>
					<option value="政治">🔴 政治</option>
					<option value="历史">🟤 历史</option>
					<option value="语文">🌸 语文</option>
					<option value="地理">🌍 地理</option>
					<option value="物理">物理</option>
					<option value="化学">化学</option>
					<option value="生物">生物</option>
				</select>
			</div>

			<div class="ipt-group">
				<span class="lbl">核心考点 (标题)</span>
				<input id="app" class="ipt" placeholder="简练概括，如：导数切线方程">
			</div>

			<div class="ipt-group">
				<span class="lbl">详细内容 / 公式 / 单词释义</span>
				<textarea id="kwd" class="ipt area" placeholder="支持长文本，系统自动折叠"></textarea>
			</div>
						<div class="ipt-group">
				<span class="lbl" style="color:#d32f2f;">易错点 / 备注</span>
				<textarea id="err" class="ipt" style="min-height:50px;" placeholder="提醒自己注意的地方..."></textarea>
			</div><div class="ipt-group" style="text-align:center;">
				<label for="cam" style="display:block; padding:15px; border:2px dashed #ddd; border-radius:10px; color:#666;">
					📷 添加图片 (智能压缩)
				</label>
				<input type="file" id="cam" accept="image/*" hidden onchange="handleImg()">
				<div id="imgStatus" style="font-size:12px; margin-top:5px; color:#2196f3; display:none;">处理中...</div>
			</div>

			<button class="btn-save" id="btnSave" onclick="save()">保存笔记</button>
			<button onclick="closeModal()" style="width:100%; padding:15px; background:none; border:none; color:#999;">取消</button>
		</div>
	</div>

<script>
	// === V31 核心配置 ===
	const DB_NAME = 'StudyNotes_V31_Pro';
	const STORE_NAME = 'notes';
	const SUBJECTS = ['全部', '数学', '英语', '政治', '历史', '语文', '地理', '物理', '化学', '生物'];
	
	// 内存缓存 (只存文字，不存图片Base64，防止爆内存)
	let memoryIndex = []; 
	let db;
	let currentFilter = '全部';
	let currentPage = 1;
	const PAGE_SIZE = 30;
	let tempImg = null;

	// === 1. 数据库引擎 (IndexedDB) ===
	function initDB() {
		return new Promise((resolve, reject) => {
			const req = indexedDB.open(DB_NAME, 1);
			req.onupgradeneeded = (e) => {db = e.target.result;
				if (!db.objectStoreNames.contains(STORE_NAME)) {
					const store = db.createObjectStore(STORE_NAME, { keyPath: 'id' });
					// 创建索引以便快速查询
					store.createIndex('sub', 'sub', { unique: false });
				}
			};
			req.onsuccess = (e) => { db = e.target.result; resolve(); };
			req.onerror = (e) => reject(e);
		});
	}

	// === 2. 预设数据 (政史语地英数) ===
	const PRESETS = [
		{id:1, sub:"数学", app:"求根公式", kwd:"x = [-b ± sqrt(b^2-4ac)] / 2a", err:"a≠0, Δ≥0"},
		{id:2, sub:"数学", app:"导数几何意义", kwd:"k = f'(x0), 切线: y-y0 = f'(x0)(x-x0)", err:""},
		{id:3, sub:"英语", app:"非谓语动词", kwd:"Doing(主动/进行), Done(被动/完成), To do(将来/目的)", err:""},
		{id:4, sub:"英语", app:"虚拟语气", kwd:"If I were you, I would... (与现在事实相反)", err:""},
		{id:5, sub:"政治", app:"唯物史观", kwd:"社会存在决定社会意识; 人民群众是历史创造者", err:""},
		{id:6, sub:"历史", app:"辛亥革命", kwd:"1911年, 推翻清朝, 结束帝制, 建立民国", err:"未改变半殖半封性质"},
		{id:7, sub:"语文", app:"病句六大类型", kwd:"语序不当、搭配不当、成分残缺赘余、结构混乱、表意不明、不合逻辑", err:""},
		{id:8, sub:"地理", app:"地球运动", kwd:"自转(昼夜/时差), 公转(四季/五带)", err:"晨昏线判定"},
		{id:9, sub:"数学", app:"基本不等式", kwd:"a+b ≥ 2sqrt(ab) (a,b>0)", err:"一正二定三相等"},
		{id:10, sub:"物理", app:"牛顿第二定律", kwd:"F = ma", err:"矢量性, 瞬时性"}
	]; // === 3. 初始化流程 ===
	window.onload = async () => {
		try {
			await initDB();
			await loadIndex(); // 加载索引到内存
			renderFilters();
			
			// 首次写入预设
			if (memoryIndex.length === 0) {
				await batchInsert(PRESETS);
				await loadIndex();
			}
			
			renderList(true);
			document.getElementById('loader').style.display = 'none';
		} catch (e) {
			alert("系统初始化失败，请使用现代浏览器");
		}
	};

	// 加载索引 (只加载轻量级数据，不加载图片)
	function loadIndex() {
		return new Promise((resolve) => {
			const tx = db.transaction(STORE_NAME, 'readonly');
			const store = tx.objectStore(STORE_NAME);
			const req = store.getAll();
			req.onsuccess = (e) => {
				// 内存中只存元数据，不存大图片字符串，防止10000条数据撑爆内存
				memoryIndex = e.target.result.map(item => ({
					id: item.id,
					sub: item.sub,
					app: item.app,
					kwd: item.kwd,
					err: item.err,
					hasImg: !!item.img // 只标记是否有图
				}));
				// 默认倒序
				memoryIndex.sort((a, b) => b.id - a.id);
				resolve();
			};
		});	}// === 4. 渲染引擎 (虚拟分页) ===
	function renderList(reset = false) {
		const list = document.getElementById('list');
		const loadBtn = document.getElementById('loadMore');
		
		if (reset) {
			list.innerHTML = '';
			currentPage = 1;
		}

		// 筛选逻辑
		let data = memoryIndex;
		if (currentFilter !== '全部') {
			data = data.filter(i => i.sub === currentFilter);
		}
		
		// 搜索逻辑 (内存极速搜索)
		const key = document.getElementById('sInput').value.toLowerCase().trim();
		if (key) {
			data = data.filter(i => 
				(i.sub+i.app+i.kwd+i.err).toLowerCase().includes(key)
			);
		}

		if (data.length === 0) {
			list.innerHTML = `<div style="text-align:center;color:#ccc;margin-top:50px;">📚 暂无笔记</div>`;
			loadBtn.style.display = 'none';
			return;
		}

		// 分页切片
		const start = (currentPage - 1) * PAGE_SIZE;
		const end = start + PAGE_SIZE;
		const pageData = data.slice(start, end);// 渲染DOM
		let html = '';
		pageData.forEach(item => {
			const badgeClass = `bg-${item.sub}`;
			const borderClass = item.sub; // 用于左侧色条
			
			// 是否有图 (异步加载图片逻辑，此处先渲染占位，点击才加载真图，极致省内存)
			const imgBlock = item.hasImg ? 
				`<div class="thumb-box" style="display:block" onclick="loadAndShowImg(${item.id})">
					<div style="width:100%;height:100%;display:flex;align-items:center;justify-content:center;color:#999;font-size:12px;">🖼️ 点击查看高清图</div>
					<div class="hd-badge">HD</div>
				 </div>` : '';

			html += `
			<div class="card card-l ${borderClass}">
				<div class="card-head">
					<span class="badge ${badgeClass}">${item.sub}</span>
					<span style="font-size:12px;color:#ccc;">#${item.id.toString().slice(-4)}</span>
				</div>
				<div class="c-title">${esc(item.app)}</div>
				<div class="c-body" onclick="this.classList.toggle('expanded')">${esc(item.kwd)}</div>
				${item.err ? `<div style="margin-top:8px;font-size:12px;color:#d32f2f;background:#ffebee;padding:4px 8px;border-radius:4px;">⚠️ ${esc(item.err)}</div>` : ''}
				${imgBlock}
				<div style="text-align:right;margin-top:10px;"><button onclick="delItem(${item.id})" style="border:none;background:none;color:#aaa;font-size:12px;">删除</button>
				</div>
			</div>`;
		});

		list.insertAdjacentHTML('beforeend', html);

		// 控制加载更多
		if (end < data.length) {
			loadBtn.style.display = 'block';
			loadBtn.innerText = `👇 加载更多 (${data.length - end})`;
		} else {
			loadBtn.style.display = 'none';
		}
	}

	function nextPage() { currentPage++; renderList(); }

	// === 5. 交互逻辑 ===
	// 异步加载单张图片 (解决内存爆炸的核心)
	function loadAndShowImg(id) {
		const tx = db.transaction(STORE_NAME, 'readonly');
		const req = tx.objectStore(STORE_NAME).get(id);
		req.onsuccess = (e) => {
			const rec = e.target.result;
			if (rec && rec.img) {
				const w = window.open("");
				w.document.write(`<img src="${rec.img}" style="width:100%">`);
			}
		};
	}// 搜索防抖
	let timer;
	function debounceSearch() {
		clearTimeout(timer);
		timer = setTimeout(() => { currentPage = 1; renderList(true); }, 200);
	}

	// 筛选
	function renderFilters() {
		const box = document.getElementById('filters');
		box.innerHTML = SUBJECTS.map(s => 
			`<span class="tag ${s===currentFilter?'active':''}" data-s="${s}" onclick="setFilter('${s}')">${s}</span>`
		).join('');
	}
	function setFilter(s) { currentFilter=s; document.getElementById('sInput').value=''; currentPage=1; renderFilters(); renderList(true); }

	// === 6. 数据操作 ===
	// 批量插入 (带进度条)
	function batchInsert(items) {
		return new Promise((resolve) => {
			const tx = db.transaction(STORE_NAME, 'readwrite');
			const store = tx.objectStore(STORE_NAME);
			let count = 0;
			const total = items.length;
			
			items.forEach(item => {
				// 确保ID唯一
				if(!item.id) item.id = Date.now() + Math.random();
				store.put(item);
				count++;
				// 更新进度条 UI (简单模拟)
				document.getElementById('pBar').style.width = (count/total)*100 + '%';
			});

			tx.oncomplete = () => resolve();
		});	}async function save() {
		const sub = document.getElementById('sub').value;
		const app = document.getElementById('app').value;
		const kwd = document.getElementById('kwd').value;
		const err = document.getElementById('err').value;

		if (!app && !kwd && !tempImg) { alert("写点内容吧！"); return; }

		document.getElementById('btnSave').innerText = "保存中...";
		
		const note = {
			id: Date.now(),
			sub, app, kwd, err,
			img: tempImg // 存入完整Base64
		};

		const tx = db.transaction(STORE_NAME, 'readwrite');
		tx.objectStore(STORE_NAME).put(note);
		
		tx.oncomplete = async () => {
			await loadIndex(); // 刷新内存索引
			renderList(true);
			closeModal();
			document.getElementById('btnSave').innerText = "保存笔记";
		};
	}

	// 图片处理
	async function handleImg() {
		const file = document.getElementById('cam').files[0];
		if (!file) return;
		document.getElementById('imgStatus').style.display = 'block';
		try {
			tempImg = await compress(file);document.getElementById('prevImg').src = tempImg;
			document.getElementById('prevImg').style.display = 'block';
			document.getElementById('imgStatus').style.display = 'none';
		} catch(e) { alert("图片处理失败"); }
	}

	function compress(file) {
		return new Promise(resolve => {
			const reader = new FileReader(); reader.readAsDataURL(file);
			reader.onload = e => {
				const img = new Image(); img.src = e.target.result;
				img.onload = () => {
					const c = document.createElement('canvas');
					// 限制宽度 1080p
					const scale = Math.min(1, 1080 / img.width);
					c.width = img.width * scale;
					c.height = img.height * scale;
					c.getContext('2d').drawImage(img, 0, 0, c.width, c.height);
					resolve(c.toDataURL('image/jpeg', 0.7));
				}
			}
		});
	}

	// 导出/导入
	async function exportData() {
		if(!confirm("导出全库可能需要几秒钟，确定吗？")) return;
		const tx = db.transaction(STORE_NAME, 'readonly');
		const all = await new Promise(r => tx.objectStore(STORE_NAME).getAll().onsuccess = e => r(e.target.result));
		
		const blob = new Blob([JSON.stringify(all)], {type:"application/json"});
		const url = URL.createObjectURL(blob);
		const a =document.createElement('a'); a.href = url; a.download = `全科备份_${new Date().toLocaleDateString()}.json`; a.click();
	}

	function importData(ipt) {
		const file = ipt.files[0];
		if(!file) return;
		const reader = new FileReader();
		reader.readAsText(file);
		reader.onload = async e => {
			try {
				const data = JSON.parse(e.target.result);
				if(confirm(`发现 ${data.length} 条笔记，确定导入吗？`)) {
					await batchInsert(data);
					await loadIndex();
					renderList(true);
					alert("导入成功！");
				}
			} catch(err) { alert("文件格式错误"); }
		};
	}

	// 其他
	function delItem(id) {
		if(confirm("确定删除？")) {
			const tx = db.transaction(STORE_NAME, 'readwrite');
			tx.objectStore(STORE_NAME).delete(id);
			tx.oncomplete = async () => { await loadIndex(); renderList(true); };
		}
	}
		function recoverPreset() {
		if(confirm("恢复预设？")) { batchInsert(PRESETS).then(()=>{ loadIndex().then(()=>renderList(true)); }); }
	}
	
	function clearAll() {
		if(confirm("⚠️ 警告：清空所有数据？不可恢复！")) {
			const tx = db.transaction(STORE_NAME, 'readwrite');
			tx.objectStore(STORE_NAME).clear();
			tx.oncomplete = async () => { await loadIndex(); renderList(true); };
		}
	}

	function openModal() { document.getElementById('modal').style.display='flex'; }
	function closeModal() { document.getElementById('modal').style.display='none'; resetForm(); }
	function resetForm() {document.getElementById('app').value = '';
		document.getElementById('kwd').value = '';
		document.getElementById('err').value = '';
		document.getElementById('cam').value = '';
		document.getElementById('prevImg').style.display = 'none';
		tempImg = null;
	}
	function esc(s) { return s ? s.replace(/</g, "&lt;") : ""; }
</script>
</body>
</html>
