# aplex<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>APLEX</title>
  <meta name="description" content="APLEX - File Manager" />
  <style>
    *{box-sizing:border-box;margin:0;padding:0}
    body{
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg,#1e3c72 0%,#2a5298 50%,#7e22ce 100%);
      color:#222;min-height:100vh;padding:24px;
    }
    .container{max-width:1200px;margin:0 auto}
    .card{
      background:rgba(255,255,255,0.95);
      backdrop-filter:blur(8px);
      border-radius:14px;padding:20px;margin-bottom:18px;
      box-shadow:0 18px 40px rgba(0,0,0,0.22);
    }
    .header{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap}
    .logo{font-weight:800;font-size:28px;letter-spacing:1px;background:linear-gradient(135deg,#667eea,#764ba2);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
    .actions{display:flex;gap:10px;align-items:center}
    .btn{background:linear-gradient(135deg,#667eea,#764ba2);color:#fff;padding:10px 14px;border-radius:10px;border:none;cursor:pointer;font-weight:700}
    .ghost{background:transparent;border:2px solid rgba(0,0,0,0.08);color:#333}
    .small{padding:6px 10px;font-size:14px;border-radius:8px}

    .upload-area{border:3px dashed #667eea;border-radius:16px;padding:40px;background:linear-gradient(135deg,rgba(102,126,234,0.05),rgba(118,75,162,0.05));text-align:center;cursor:pointer}
    .file-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:18px;margin-top:18px}
    .file-card{background:#fff;border-radius:12px;padding:14px;border:2px solid #e6e6e6;position:relative}
    .file-preview{height:150px;border-radius:10px;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,rgba(102,126,234,0.06),rgba(118,75,162,0.06));overflow:hidden;cursor:pointer}
    .file-preview img,.file-preview video{width:100%;height:100%;object-fit:cover}
    .file-type-badge{position:absolute;top:12px;left:12px;padding:6px 10px;border-radius:8px;font-weight:700;font-size:12px;color:#fff}
    .badge-psd{background:#31c5f0}
    .badge-image{background:#34d399}
    .badge-video{background:#f472b6}
    .badge-pdf{background:#ef4444}

    .file-info{margin-top:10px}
    .file-name{font-weight:700;font-size:14px;word-break:break-word}
    .file-meta{font-size:12px;color:#666;margin-top:6px;display:flex;gap:10px;align-items:center}
    .action-buttons{display:flex;gap:8px;margin-top:12px}
    .download-btn{flex:1;background:#10b981;color:#fff;border:none;padding:8px;border-radius:8px;cursor:pointer;font-weight:700}
    .view-btn{flex:1;background:#3b82f6;color:#fff;border:none;padding:8px;border-radius:8px;cursor:pointer;font-weight:700}
    .delete-btn{background:#ef4444;color:#fff;border:none;padding:8px;border-radius:8px;width:100%;margin-top:10px;font-weight:700}

    .stats{display:flex;gap:12px;margin-top:10px;flex-wrap:wrap}
    .stat-box{background:linear-gradient(135deg,rgba(102,126,234,0.08),rgba(118,75,162,0.08));padding:12px;border-radius:10px;min-width:140px}
    .stat-number{font-weight:800;font-size:20px;background:linear-gradient(135deg,#667eea,#764ba2);-webkit-background-clip:text;-webkit-text-fill-color:transparent}

    .modal{display:none;position:fixed;z-index:999;left:0;top:0;width:100%;height:100%;background:rgba(0,0,0,0.7);align-items:center;justify-content:center}
    .modal.active{display:flex}
    .modal-content{background:#fff;border-radius:12px;padding:14px;max-width:95%;max-height:90%;overflow:auto}
    .modal-header{display:flex;align-items:center;justify-content:space-between;padding-bottom:8px;border-bottom:1px solid #eee}
    .close-modal{background:transparent;border:none;font-size:22px;cursor:pointer}

    .admin-badge{background:#111;color:#fff;padding:6px 10px;border-radius:8px;font-weight:700}
    @media (max-width:700px){.header{flex-direction:column;align-items:flex-start}}
  </style>
</head>
<body>
  <div class="container">
    <div class="header card">
      <div style="display:flex;gap:12px;align-items:center">
        <div class="logo">⚡ APLEX</div>
      </div>
      <div class="actions">
        <button class="btn ghost small" onclick="openAdminModal()">Admin Login</button>
        <button id="adminLogoutBtn" class="btn small" style="display:none;background:#ef4444" onclick="adminLogout()">Logout</button>
        <span id="adminBadge" class="admin-badge" style="display:none">ADMIN</span>
      </div>
    </div>

    <div class="card">
      <h3>Upload Files</h3>
      <div id="uploadArea" class="upload-area" onclick="document.getElementById('fileInput').click()">
        <div style="font-size:40px;margin-bottom:8px">☁️</div>
        <div style="font-weight:700">Drag & Drop or Click to upload</div>
        <div style="color:#666;font-size:13px;margin-top:6px">PSD, JPG, PNG, MP4, PDF supported</div>
        <input type="file" id="fileInput" style="display:none" multiple accept=".psd,.jpg,.jpeg,.png,.gif,.webp,.mp4,.mov,.avi,.mkv,.pdf">
      </div>

      <div class="stats">
        <div class="stat-box">
          <div class="stat-number" id="totalFiles">0</div>
          <div style="font-size:12px;color:#666;margin-top:6px">Total Files</div>
        </div>
        <div class="stat-box">
          <div class="stat-number" id="totalSize">0 MB</div>
          <div style="font-size:12px;color:#666;margin-top:6px">Total Size</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <h3>Your Files</h3>
        <div>
          <button class="btn ghost small" onclick="filterFiles('all')">All</button>
          <button class="btn ghost small" onclick="filterFiles('image')">Images</button>
          <button class="btn ghost small" onclick="filterFiles('video')">Videos</button>
          <button class="btn ghost small" onclick="filterFiles('pdf')">PDF</button>
          <button class="btn ghost small" onclick="filterFiles('psd')">PSD</button>
        </div>
      </div>

      <div id="fileGrid" class="file-grid">
        <div style="grid-column:1/-1;text-align:center;padding:40px;color:#666">
          <div style="font-size:48px">📭</div>
          <h3>No files yet</h3>
          <p>Upload your first file to get started</p>
        </div>
      </div>
    </div>
  </div>

  <div id="adminModal" class="modal">
    <div class="modal-content">
      <div class="modal-header">
        <strong>Admin Login</strong>
        <button class="close-modal" onclick="closeAdminModal()">×</button>
      </div>
      <p>Enter admin password:</p>
      <input id="adminPassInput" type="password" placeholder="Admin password" style="padding:10px;border-radius:8px;width:100%;margin-top:8px">
      <div style="display:flex;gap:10px;margin-top:12px">
        <button class="btn" onclick="adminLogin()">Login</button>
        <button class="btn ghost" onclick="closeAdminModal()">Cancel</button>
      </div>
    </div>
  </div>

  <div id="viewModal" class="modal">
    <div class="modal-content" style="max-width:900px">
      <div class="modal-header">
        <div id="modalTitle">View File</div>
        <button class="close-modal" onclick="closeModal()">×</button>
      </div>
      <div id="modalBody" style="padding-top:12px"></div>
    </div>
  </div>

<script>
let files = [];
let currentFilter = 'all';
const ADMIN_PASSWORD = '123';

function isAdmin(){return sessionStorage.getItem('isAdmin')==='true';}
function openAdminModal(){document.getElementById('adminModal').classList.add('active');}
function closeAdminModal(){document.getElementById('adminModal').classList.remove('active');}
function adminLogin(){
  if(document.getElementById('adminPassInput').value===ADMIN_PASSWORD){
    sessionStorage.setItem('isAdmin','true');
    document.getElementById('adminLogoutBtn').style.display='inline-block';
    document.getElementById('adminBadge').style.display='inline-block';
    closeAdminModal();updateDisplay();
  } else alert('Incorrect password');
}
function adminLogout(){
  sessionStorage.removeItem('isAdmin');
  document.getElementById('adminLogoutBtn').style.display='none';
  document.getElementById('adminBadge').style.display='none';
  updateDisplay();
}

const uploadArea=document.getElementById('uploadArea');
const fileInput=document.getElementById('fileInput');
uploadArea.addEventListener('dragover',e=>{e.preventDefault();});
uploadArea.addEventListener('drop',e=>{e.preventDefault();handleFiles(e.dataTransfer.files);});
fileInput.addEventListener('change',e=>handleFiles(e.target.files));

function handleFiles(list){
  if(!isAdmin()) return alert('Only admin can upload');
  Array.from(list).forEach(file=>{
    const ext=file.name.split('.').pop().toLowerCase();
    let type=null;
    if(ext==='psd') type='psd';
    else if(['jpg','jpeg','png','gif','webp'].includes(ext)) type='image';
    else if(['mp4','mov','avi','mkv'].includes(ext)) type='video';
    else if(ext==='pdf') type='pdf';
    if(!type) return;

    const reader=new FileReader();
    reader.onload=e=>{
      files.push({id:Date.now()+Math.random(),name:file.name,type,type,size:file.size,data:e.target.result,uploadDate:new Date()});
      updateDisplay();
    };
    reader.readAsDataURL(file);
  });
}

function deleteFile(id){
  files = files.filter(f=>f.id!=id);
  updateDisplay();
}

function downloadFile(id){
  const f=files.find(x=>x.id==id);
  const a=document.createElement('a');
  a.href=f.data;
  a.download=f.name;
  a.click();
}

function viewFile(id){
  const f=files.find(x=>x.id==id);
  document.getElementById('modalBody').innerHTML=
    f.type==='image'?`<img src='${f.data}' style='width:100%'>`:
    f.type==='video'?`<video src='${f.data}' controls autoplay style='width:100%'></video>`:
    `<iframe src='${f.data}' style='width:100%;height:70vh'></iframe>`;
  document.getElementById('viewModal').classList.add('active');
}

function closeModal(){
  document.getElementById('viewModal').classList.remove('active');
  document.getElementById('modalBody').innerHTML='';
}

function filterFiles(type){currentFilter=type;updateDisplay();}

function updateDisplay(){
  const list=currentFilter==='all'?files:files.filter(f=>f.type===currentFilter);
  const grid=document.getElementById('fileGrid');

  if(list.length===0){
    grid.innerHTML=`<div style="grid-column:1/-1;text-align:center;padding:40px;color:#666">
      <div style="font-size:48px">📭</div>
      <h3>No files found</h3>
    </div>`;
  } else {
    grid.innerHTML=list.map(file=>`
      <div class='file-card' data-id='${file.id}'>
        <div class='file-type-badge badge-${file.type}'>${file.type.toUpperCase()}</div>
        <div class='file-preview'></div>
        <div class='file-info'>
          <div class='file-name'>${file.name}</div>
          <div class='file-meta'>${(file.size/1024/1024).toFixed(1)} MB</div>
        </div>
        <div class='action-buttons'>
          <button class='download-btn'>Download</button>
          <button class='view-btn'>View</button>
        </div>
        ${isAdmin()?`<button class='delete-btn'>Delete</button>`:''}
      </div>`).join('');

    // Add previews
    grid.querySelectorAll('.file-card').forEach(card=>{
      const id = card.dataset.id;
      const file = files.find(f=>f.id==id);
      const preview = card.querySelector('.file-preview');
      preview.innerHTML = file.type==='image'?`<img src='${file.data}'>`:
                          file.type==='video'?`<video src='${file.data}'></video>`:
                          `<div style='font-size:48px'>📄</div>`;
    });

    // Attach events
    grid.querySelectorAll('.delete-btn').forEach(btn=>{
      btn.addEventListener('click',e=>{
        const id=e.target.closest('.file-card').dataset.id;
        deleteFile(id);
      });
    });
    grid.querySelectorAll('.view-btn').forEach(btn=>{
      btn.addEventListener('click',e=>{
        const id=e.target.closest('.file-card').dataset.id;
        viewFile(id);
      });
    });
    grid.querySelectorAll('.download-btn').forEach(btn=>{
      btn.addEventListener('click',e=>{
        const id=e.target.closest('.file-card').dataset.id;
        downloadFile(id);
      });
    });
    grid.querySelectorAll('.file-preview').forEach(preview=>{
      preview.addEventListener('click',e=>{
        const id=e.target.closest('.file-card').dataset.id;
        viewFile(id);
      });
    });
  }

  document.getElementById('totalFiles').textContent=files.length;
  const totalSize=files.reduce((s,f)=>s+f.size,0);
  document.getElementById('totalSize').textContent=(totalSize/1024/1024).toFixed(1)+' MB';
}
</script>
</body>
</html>
