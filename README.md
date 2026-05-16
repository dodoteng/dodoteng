import { useState, useEffect, useRef } from "react";

const SURGERY_TYPES = ["眼綜合","鼻綜合","抽脂","牙貼片","植髮","隆乳","皮貼骨"];
const STORAGE_KEY = "sh_med_mobile_v1";
const NUM_CN = ["一","二","三","四","五","六","七","八","九","十","十一","十二"];

function uid() { return Date.now().toString(36) + Math.random().toString(36).slice(2,6); }
function defaultSurgeries() { return Object.fromEntries(SURGERY_TYPES.map(t=>[t,{checked:false,notes:""}])); }
function newRecord(n) {
  return { id:uid(), label:`第${NUM_CN[n]??n+1}次手術`, surgeryDate:"", stitchDate:"",
    surgeries:defaultSurgeries(), quoteTWD:"", quoteRMB:"",
    costs:{hospital:"",medicine:"",flight:"",hotel:"",rebate:""}, exchangeRate:"4.42" };
}
function calcProfit(rec) {
  const r=parseFloat(rec.exchangeRate)||0;
  const c=rec.costs;
  const hospital=parseFloat(c.hospital)||0, hotel=parseFloat(c.hotel)||0;
  const medicine=parseFloat(c.medicine)||0, flight=parseFloat(c.flight)||0, rebate=parseFloat(c.rebate)||0;
  const qTWD=parseFloat(rec.quoteTWD)||0;
  const qRMB=parseFloat(rec.quoteRMB)||0;
  // TWD profit: 台幣報價 - (院方+酒店)*rate - 藥品 - 機票 - 退佣
  const twd = rec.quoteTWD!=="" ? qTWD - (hospital+hotel)*r - medicine - flight - rebate : null;
  // RMB profit: 人民幣報價 - 院方 - 酒店 - (藥品+機票+退佣)/rate
  const rmb = rec.quoteRMB!=="" ? qRMB - hospital - hotel - (r>0?(medicine+flight+rebate)/r:0) : null;
  return { twd, rmb };
}
// For list/tab display: prefer TWD, fallback RMB
function calcProfitDisplay(rec) {
  const { twd, rmb } = calcProfit(rec);
  return twd ?? (rmb !== null ? rmb * (parseFloat(rec.exchangeRate)||1) : 0);
}
function fmtProfit(n, prefix="NT$") {
  if(n===null||isNaN(n)) return "—";
  return (n>=0?"+":"")+prefix+Math.abs(Math.round(n)).toLocaleString();
}
function fmtK(n) {
  if(n===null||n===undefined||isNaN(n)||n===0) return "—";
  const k=Math.round(n/1000);
  return (n>=0?"+":"")+k+"k";
}

async function loadData() {
  try { const r=await window.storage.get(STORAGE_KEY); return r?JSON.parse(r.value):{clients:[]}; }
  catch { return {clients:[]}; }
}
async function saveData(d) { try { await window.storage.set(STORAGE_KEY,JSON.stringify(d)); } catch{} }

// ── Main App ──────────────────────────────────────────────────
export default function App() {
  const [clients, setClients] = useState([]);
  const [loaded, setLoaded] = useState(false);
  const [screen, setScreen] = useState("list"); // list | addClient | client | addRecord
  const [clientId, setClientId] = useState(null);
  const [recordId, setRecordId] = useState(null);
  const [search, setSearch] = useState("");

  useEffect(() => { loadData().then(d=>{setClients(d.clients||[]);setLoaded(true);}); },[]);
  useEffect(() => { if(loaded) saveData({clients}); },[clients,loaded]);

  function updClient(id,fn) { setClients(cs=>cs.map(c=>c.id===id?fn(c):c)); }
  function addClient(name,cat) {
    const c={id:uid(),name,category:cat,records:[newRecord(0)]};
    setClients(cs=>[...cs,c]);
    setClientId(c.id); setRecordId(c.records[0].id); setScreen("client");
  }
  function addRecord(cid) {
    let newId;
    updClient(cid,c=>{const rec=newRecord(c.records.length);newId=rec.id;return{...c,records:[...c.records,rec]};});
    setTimeout(()=>{ setRecordId(newId); },0);
  }
  function updRecord(cid,rid,fn) { updClient(cid,c=>({...c,records:c.records.map(r=>r.id===rid?fn(r):r)})); }
  function delRecord(cid,rid) {
    updClient(cid,c=>{
      const recs=c.records.filter(r=>r.id!==rid);
      const next=recs.length?recs:[newRecord(0)];
      if(recs.length===0) setTimeout(()=>setRecordId(next[0].id),0);
      else setTimeout(()=>setRecordId(next[next.length-1].id),0);
      return{...c,records:next.length?next:[newRecord(0)]};
    });
  }
  function delClient(cid) { setClients(cs=>cs.filter(c=>c.id!==cid)); setScreen("list"); }

  const client = clients.find(c=>c.id===clientId)||null;
  const record = client?.records.find(r=>r.id===recordId)||client?.records[0]||null;
  const filtered = clients.filter(c=>c.name.includes(search));

  if(!loaded) return <div style={{minHeight:"100vh",background:"#0a0a0a",display:"flex",alignItems:"center",justifyContent:"center",color:"#555",fontFamily:"sans-serif",fontSize:14}}>載入中…</div>;

  return (
    <div style={{minHeight:"100vh",background:"#0a0a0a",color:"#f0ece4",fontFamily:"'Noto Sans TC',sans-serif",maxWidth:430,margin:"0 auto",position:"relative",overflowX:"hidden"}}>
      <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet"/>
      <style>{`
        *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
        input,textarea,select{font-family:'Noto Sans TC',sans-serif;}
        input[type=number]::-webkit-inner-spin-button{opacity:0.3;}
        input::placeholder,textarea::placeholder{color:#3a3a3a;}
        ::-webkit-scrollbar{width:3px;height:3px;}
        ::-webkit-scrollbar-thumb{background:#2a2a2a;border-radius:3px;}
        .press:active{opacity:0.7;transform:scale(0.97);}
        .row-press:active{background:#1a1a1a !important;}
      `}</style>

      {screen==="list" && (
        <ListScreen
          clients={filtered} allCount={clients.length}
          search={search} onSearch={setSearch}
          onSelect={(cid,rid)=>{setClientId(cid);setRecordId(rid);setScreen("client");}}
          onAdd={()=>setScreen("addClient")}
        />
      )}
      {screen==="addClient" && (
        <AddClientScreen onAdd={addClient} onBack={()=>setScreen("list")} />
      )}
      {screen==="client" && client && record && (
        <ClientScreen
          client={client} record={record}
          onBack={()=>setScreen("list")}
          onSelectRecord={rid=>setRecordId(rid)}
          onAddRecord={()=>addRecord(client.id)}
          onUpdateRecord={(rid,fn)=>updRecord(client.id,rid,fn)}
          onDeleteRecord={rid=>delRecord(client.id,rid)}
          onDeleteClient={()=>delClient(client.id)}
        />
      )}
    </div>
  );
}

// ── List Screen ───────────────────────────────────────────────
function ListScreen({clients,allCount,search,onSearch,onSelect,onAdd}) {
  return (
    <div style={{minHeight:"100vh",display:"flex",flexDirection:"column"}}>
      {/* Header */}
      <div style={{padding:"52px 20px 16px",background:"#0a0a0a",position:"sticky",top:0,zIndex:10,borderBottom:"1px solid #141414"}}>
        <div style={{fontSize:10,letterSpacing:"0.2em",color:"#c8a96e",textTransform:"uppercase",marginBottom:4}}>上海醫美管理系統</div>
        <div style={{fontSize:24,fontWeight:700,marginBottom:14}}>客戶資料</div>
        <div style={{position:"relative"}}>
          <span style={{position:"absolute",left:12,top:"50%",transform:"translateY(-50%)",fontSize:16,color:"#3a3a3a"}}>🔍</span>
          <input type="text" placeholder="搜尋客戶姓名…" value={search} onChange={e=>onSearch(e.target.value)}
            style={{width:"100%",background:"#141414",border:"1px solid #222",borderRadius:12,color:"#f0ece4",padding:"11px 14px 11px 38px",fontSize:14,outline:"none"}}/>
        </div>
      </div>

      {/* List */}
      <div style={{flex:1,padding:"8px 16px 100px"}}>
        {clients.length===0 && (
          <div style={{display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",height:300,gap:12,color:"#444"}}>
            <div style={{fontSize:40}}>🏥</div>
            <div style={{fontSize:14}}>{allCount===0?"尚無客戶，點下方新增":"查無結果"}</div>
          </div>
        )}
        {clients.map(c=>{
          const total=c.records.reduce((s,r)=>s+calcProfitDisplay(r),0);
          const pColor=total>0?"#6ee7b7":total<0?"#f87171":"#444";
          const lastRec=c.records[c.records.length-1];
          const checkedItems=SURGERY_TYPES.filter(t=>lastRec.surgeries[t]?.checked);
          return (
            <button key={c.id} className="row-press"
              onClick={()=>onSelect(c.id,lastRec.id)}
              style={{width:"100%",textAlign:"left",background:"#121212",border:"1px solid #1e1e1e",borderRadius:16,padding:"16px 16px",cursor:"pointer",marginBottom:10,display:"flex",alignItems:"center",gap:14,transition:"background 0.1s"}}>
              {/* Avatar */}
              <div style={{width:46,height:46,borderRadius:14,background:"#1e1e1e",border:"1px solid #2a2a2a",display:"flex",alignItems:"center",justifyContent:"center",fontSize:18,flexShrink:0}}>
                {c.name[0]}
              </div>
              <div style={{flex:1,minWidth:0}}>
                <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start"}}>
                  <div style={{fontSize:15,fontWeight:600,marginBottom:3}}>{c.name}</div>
                  <div style={{fontFamily:"'DM Mono',monospace",fontSize:13,color:pColor,flexShrink:0,marginLeft:8}}>{fmtK(total)}</div>
                </div>
                <div style={{display:"flex",gap:6,alignItems:"center",flexWrap:"wrap"}}>
                  <Tag color="#c8a96e">{c.category==="direct"?"直接對接":"代理對接"}</Tag>
                  <Tag color="#666">{c.records.length}次紀錄</Tag>
                  {checkedItems.slice(0,2).map(t=><Tag key={t} color="#555">{t}</Tag>)}
                </div>
              </div>
              <div style={{color:"#333",fontSize:18}}>›</div>
            </button>
          );
        })}
      </div>

      {/* FAB */}
      <div style={{position:"fixed",bottom:0,left:"50%",transform:"translateX(-50%)",width:"100%",maxWidth:430,padding:"12px 20px 28px",background:"linear-gradient(to top,#0a0a0a 60%,transparent)",pointerEvents:"none"}}>
        <button className="press" onClick={onAdd}
          style={{width:"100%",background:"#c8a96e",border:"none",borderRadius:16,color:"#0a0a0a",fontWeight:700,fontSize:16,padding:"16px 0",cursor:"pointer",fontFamily:"inherit",boxShadow:"0 4px 24px rgba(200,169,110,0.3)",pointerEvents:"all",transition:"all 0.15s"}}>
          + 新增客戶
        </button>
      </div>
    </div>
  );
}

// ── Add Client Screen ────────────────────────────────────────
function AddClientScreen({onAdd,onBack}) {
  const [name,setName]=useState("");
  const [cat,setCat]=useState("direct");
  return (
    <div style={{minHeight:"100vh",display:"flex",flexDirection:"column"}}>
      <TopBar title="新增客戶" onBack={onBack}/>
      <div style={{padding:"24px 20px",display:"flex",flexDirection:"column",gap:20}}>
        <Section>
          <SectionLabel>客戶姓名</SectionLabel>
          <input autoFocus value={name} onChange={e=>setName(e.target.value)}
            placeholder="輸入客戶姓名" style={INPUT}
            onKeyDown={e=>e.key==="Enter"&&name.trim()&&onAdd(name.trim(),cat)}/>
        </Section>
        <Section>
          <SectionLabel>客戶分類</SectionLabel>
          <div style={{display:"flex",gap:10}}>
            {[["direct","直接對接"],["agent","代理對接"]].map(([v,l])=>(
              <button key={v} className="press" onClick={()=>setCat(v)}
                style={{flex:1,padding:"14px 0",borderRadius:14,border:"1px solid",borderColor:cat===v?"#c8a96e":"#222",background:cat===v?"#1e1a10":"#141414",color:cat===v?"#c8a96e":"#555",cursor:"pointer",fontSize:15,fontFamily:"inherit",fontWeight:cat===v?700:400,transition:"all 0.15s"}}>
                {l}
              </button>
            ))}
          </div>
        </Section>
        <button className="press" onClick={()=>name.trim()&&onAdd(name.trim(),cat)}
          style={{...BTN_PRIMARY,marginTop:8}}>建立客戶</button>
      </div>
    </div>
  );
}

// ── Client Screen ─────────────────────────────────────────────
function ClientScreen({client,record,onBack,onSelectRecord,onAddRecord,onUpdateRecord,onDeleteRecord,onDeleteClient}) {
  const [showDelete,setShowDelete]=useState(false);
  const tabsRef=useRef(null);
  const prevLen=useRef(client.records.length);
  const totalProfit=client.records.reduce((s,r)=>s+calcProfitDisplay(r),0);
  const tColor=totalProfit>0?"#6ee7b7":totalProfit<0?"#f87171":"#8a8a8a";

  useEffect(()=>{
    if(client.records.length>prevLen.current){
      tabsRef.current?.scrollTo({left:9999,behavior:"smooth"});
    }
    prevLen.current=client.records.length;
  },[client.records.length]);

  return (
    <div style={{minHeight:"100vh",display:"flex",flexDirection:"column"}}>
      {/* Header */}
      <div style={{background:"#0a0a0a",borderBottom:"1px solid #141414",position:"sticky",top:0,zIndex:10}}>
        <div style={{display:"flex",alignItems:"center",gap:12,padding:"52px 20px 12px"}}>
          <button className="press" onClick={onBack}
            style={{background:"#141414",border:"1px solid #222",borderRadius:10,color:"#f0ece4",padding:"8px 12px",cursor:"pointer",fontSize:14,fontFamily:"inherit",whiteSpace:"nowrap"}}>
            ‹ 返回
          </button>
          <div style={{flex:1,minWidth:0}}>
            <div style={{fontSize:12,color:"#c8a96e",marginBottom:2}}>{client.category==="direct"?"直接對接":"代理對接"}</div>
            <div style={{fontSize:18,fontWeight:700,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{client.name}</div>
          </div>
          <div style={{textAlign:"right",flexShrink:0}}>
            <div style={{fontSize:10,color:"#555",marginBottom:2}}>累計利潤</div>
            <div style={{fontFamily:"'DM Mono',monospace",fontSize:14,color:tColor}}>{fmtK(totalProfit)}</div>
          </div>
        </div>

        {/* Tabs */}
        <div ref={tabsRef} style={{display:"flex",overflowX:"auto",paddingBottom:0,scrollbarWidth:"none",WebkitScrollbarWidth:"none"}}>
          <style>{`.tabs::-webkit-scrollbar{display:none;}`}</style>
          {client.records.map(r=>{
            const p=calcProfitDisplay(r);
            const pColor=p>0?"#6ee7b7":p<0?"#f87171":"#444";
            const active=r.id===record.id;
            return (
              <button key={r.id} onClick={()=>onSelectRecord(r.id)}
                style={{flexShrink:0,padding:"10px 16px 12px",border:"none",background:"none",cursor:"pointer",fontFamily:"inherit",borderBottom:`2px solid ${active?"#c8a96e":"transparent"}`,transition:"all 0.15s",display:"flex",flexDirection:"column",alignItems:"center",gap:2}}>
                <span style={{fontSize:12,color:active?"#f0ece4":"#555",fontWeight:active?700:400,whiteSpace:"nowrap"}}>{r.label}</span>
                <span style={{fontFamily:"'DM Mono',monospace",fontSize:10,color:pColor}}>{p!==0?fmtK(p):"—"}</span>
              </button>
            );
          })}
          <button onClick={onAddRecord}
            style={{flexShrink:0,padding:"10px 16px 12px",border:"none",background:"none",cursor:"pointer",fontFamily:"inherit",fontSize:12,color:"#c8a96e",borderBottom:"2px solid transparent",whiteSpace:"nowrap"}}>
            + 新增
          </button>
        </div>
      </div>

      {/* Record Form */}
      <div style={{flex:1,overflowY:"auto",padding:"16px 16px 120px"}}>
        <RecordForm
          key={record.id}
          record={record}
          canDelete={client.records.length>1}
          onChange={fn=>onUpdateRecord(record.id,fn)}
          onDelete={()=>onDeleteRecord(record.id)}
        />
        {/* Danger zone */}
        <div style={{marginTop:32,paddingTop:20,borderTop:"1px solid #1a1a1a"}}>
          <button className="press" onClick={()=>setShowDelete(true)}
            style={{width:"100%",background:"none",border:"1px solid #2a2a2a",borderRadius:14,color:"#555",padding:"14px 0",cursor:"pointer",fontSize:14,fontFamily:"inherit"}}>
            刪除客戶 {client.name}
          </button>
        </div>
      </div>

      {/* Confirm Delete Modal */}
      {showDelete&&(
        <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,0.85)",display:"flex",alignItems:"flex-end",justifyContent:"center",zIndex:100}}>
          <div style={{background:"#141414",borderRadius:"20px 20px 0 0",padding:"28px 20px 40px",width:"100%",maxWidth:430}}>
            <div style={{fontSize:16,fontWeight:700,marginBottom:8}}>確定刪除客戶？</div>
            <div style={{fontSize:14,color:"#666",marginBottom:24}}>刪除「{client.name}」及所有手術紀錄，此動作無法復原。</div>
            <div style={{display:"flex",flexDirection:"column",gap:10}}>
              <button className="press" onClick={onDeleteClient}
                style={{width:"100%",background:"#7f1d1d",border:"none",borderRadius:14,color:"#fca5a5",padding:"15px 0",cursor:"pointer",fontSize:15,fontFamily:"inherit",fontWeight:700}}>
                確定刪除
              </button>
              <button className="press" onClick={()=>setShowDelete(false)}
                style={{width:"100%",background:"#1a1a1a",border:"none",borderRadius:14,color:"#ccc",padding:"15px 0",cursor:"pointer",fontSize:15,fontFamily:"inherit"}}>
                取消
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

// ── Record Form ───────────────────────────────────────────────
function RecordForm({record,canDelete,onChange,onDelete}) {
  const [open,setOpen]=useState({info:true,surgery:true,quote:false,rate:false,cost:false,profit:true});
  const [fetchingRate,setFetchingRate]=useState(false);
  const [rateMsg,setRateMsg]=useState("");
  const [confirmDel,setConfirmDel]=useState(false);

  function toggle(k){setOpen(o=>({...o,[k]:!o[k]}))}
  function set(f,v){onChange(r=>({...r,[f]:v}));}
  function setCost(f,v){onChange(r=>({...r,costs:{...r.costs,[f]:v}}));}
  function toggleSurg(t){onChange(r=>({...r,surgeries:{...r.surgeries,[t]:{...r.surgeries[t],checked:!r.surgeries[t].checked}}}));}
  function setNote(t,v){onChange(r=>({...r,surgeries:{...r.surgeries,[t]:{...r.surgeries[t],notes:v}}}));}

  async function fetchRate(){
    setFetchingRate(true);setRateMsg("");
    try{
      const res=await fetch("https://api.frankfurter.app/latest?from=CNY&to=TWD");
      const d=await res.json();
      const rate=d.rates?.TWD;
      if(rate){set("exchangeRate",rate.toFixed(4));setRateMsg(`✓ ${d.date} 即時匯率`);}
      else setRateMsg("❌ 無法取得");
    }catch{setRateMsg("❌ 網路錯誤");}
    finally{setFetchingRate(false);}
  }

  const r=parseFloat(record.exchangeRate)||0;
  const c=record.costs;
  const {twd:profitTWD, rmb:profitRMB}=calcProfit(record);
  const mainProfit=profitTWD??profitRMB;
  const pColor=mainProfit>0?"#6ee7b7":mainProfit<0?"#f87171":"#8a8a8a";
  const hospital=parseFloat(c.hospital)||0, hotel=parseFloat(c.hotel)||0;
  const medicine=parseFloat(c.medicine)||0, flight=parseFloat(c.flight)||0, rebate=parseFloat(c.rebate)||0;
  const checked=SURGERY_TYPES.filter(t=>record.surgeries[t]?.checked);

  return (
    <div style={{display:"flex",flexDirection:"column",gap:12}}>
      {/* Record label */}
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",paddingBottom:4}}>
        <input value={record.label} onChange={e=>set("label",e.target.value)}
          style={{background:"none",border:"none",outline:"none",color:"#f0ece4",fontSize:16,fontWeight:700,fontFamily:"inherit",padding:0,flex:1}}/>
        {canDelete&&(
          confirmDel
            ? <div style={{display:"flex",gap:8}}>
                <button className="press" onClick={()=>setConfirmDel(false)} style={{background:"#1a1a1a",border:"none",borderRadius:8,color:"#888",padding:"6px 12px",cursor:"pointer",fontSize:12,fontFamily:"inherit"}}>取消</button>
                <button className="press" onClick={onDelete} style={{background:"#7f1d1d",border:"none",borderRadius:8,color:"#fca5a5",padding:"6px 12px",cursor:"pointer",fontSize:12,fontFamily:"inherit",fontWeight:700}}>確認</button>
              </div>
            : <button className="press" onClick={()=>setConfirmDel(true)}
                style={{background:"none",border:"1px solid #2a2a2a",borderRadius:8,color:"#555",padding:"6px 10px",cursor:"pointer",fontSize:11,fontFamily:"inherit"}}>刪除</button>
        )}
      </div>

      {/* 手術資訊 */}
      <Accordion title="手術資訊" accent="#818cf8" open={open.info} onToggle={()=>toggle("info")}>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12}}>
          <FieldBlock label="手術日期">
            <input type="date" value={record.surgeryDate} onChange={e=>set("surgeryDate",e.target.value)} style={INPUT}/>
          </FieldBlock>
          <FieldBlock label="拆線日期">
            <input type="date" value={record.stitchDate} onChange={e=>set("stitchDate",e.target.value)} style={INPUT}/>
          </FieldBlock>
        </div>
      </Accordion>

      {/* 手術項目 */}
      <Accordion title="手術項目" accent="#c8a96e" open={open.surgery} onToggle={()=>toggle("surgery")}
        badge={checked.length?`${checked.length}項`:null}>
        <div style={{display:"flex",flexWrap:"wrap",gap:8,marginBottom:checked.length?16:0}}>
          {SURGERY_TYPES.map(t=>{
            const on=record.surgeries[t]?.checked;
            return (
              <button key={t} className="press" onClick={()=>toggleSurg(t)}
                style={{padding:"9px 16px",borderRadius:20,border:"1px solid",borderColor:on?"#c8a96e":"#222",background:on?"#1e1a10":"#141414",color:on?"#c8a96e":"#555",cursor:"pointer",fontSize:14,fontFamily:"inherit",fontWeight:on?700:400,transition:"all 0.15s"}}>
                {on?"✓ ":""}{t}
              </button>
            );
          })}
        </div>
        {checked.map(t=>(
          <div key={t} style={{marginTop:14}}>
            <div style={{fontSize:12,color:"#c8a96e",marginBottom:6,fontWeight:600}}>{t} 細項</div>
            <textarea value={record.surgeries[t].notes} onChange={e=>setNote(t,e.target.value)}
              placeholder={`輸入${t}細項，例如：鼻樑、鼻頭、鼻翼縮小`} rows={3}
              style={{...INPUT,resize:"none",lineHeight:1.7}}/>
          </div>
        ))}
      </Accordion>

      {/* 報價 */}
      <Accordion title="報價資訊" accent="#38bdf8" open={open.quote} onToggle={()=>toggle("quote")}>
        <div style={{display:"flex",flexDirection:"column",gap:12}}>
          <FieldBlock label="台幣報價 TWD">
            <MoneyIn prefix="NT$" color="#38bdf8" value={record.quoteTWD} onChange={v=>set("quoteTWD",v)}/>
          </FieldBlock>
          <FieldBlock label="人民幣報價 RMB">
            <MoneyIn prefix="¥" color="#f59e0b" value={record.quoteRMB} onChange={v=>set("quoteRMB",v)}/>
          </FieldBlock>
        </div>
      </Accordion>

      {/* 匯率 */}
      <Accordion title="匯率設定" accent="#a78bfa" open={open.rate} onToggle={()=>toggle("rate")}>
        <div style={{display:"flex",flexDirection:"column",gap:10}}>
          <div style={{display:"flex",alignItems:"center",gap:10}}>
            <span style={{color:"#a78bfa",fontFamily:"'DM Mono',monospace",fontSize:13,whiteSpace:"nowrap",flexShrink:0}}>¥ 1 =</span>
            <input type="number" step="0.0001" value={record.exchangeRate} onChange={e=>set("exchangeRate",e.target.value)}
              style={{...INPUT,flex:1}}/>
            <span style={{color:"#555",fontSize:13,flexShrink:0}}>TWD</span>
          </div>
          <button className="press" onClick={fetchRate} disabled={fetchingRate}
            style={{width:"100%",background:"#1a1018",border:"1px solid #2e1a4a",borderRadius:12,color:"#a78bfa",padding:"13px 0",cursor:"pointer",fontSize:14,fontFamily:"inherit",opacity:fetchingRate?0.6:1,transition:"all 0.15s"}}>
            {fetchingRate?"取得中…":"🔄 取得即時匯率"}
          </button>
          {rateMsg&&<div style={{fontSize:12,color:rateMsg.startsWith("✓")?"#6ee7b7":"#f87171",textAlign:"center"}}>{rateMsg}</div>}
        </div>
      </Accordion>

      {/* 成本 */}
      <Accordion title="成本紀錄" accent="#f472b6" open={open.cost} onToggle={()=>toggle("cost")}>
        <div style={{display:"flex",flexDirection:"column",gap:12}}>
          <FieldBlock label="院方成本（人民幣）">
            <MoneyIn prefix="¥" color="#f59e0b" value={c.hospital} onChange={v=>setCost("hospital",v)}/>
          </FieldBlock>
          <FieldBlock label="酒店成本（人民幣）">
            <MoneyIn prefix="¥" color="#f59e0b" value={c.hotel} onChange={v=>setCost("hotel",v)}/>
          </FieldBlock>
          <FieldBlock label="客人藥品成本（台幣）">
            <MoneyIn prefix="NT$" color="#f472b6" value={c.medicine} onChange={v=>setCost("medicine",v)}/>
          </FieldBlock>
          <FieldBlock label="機票成本（台幣）">
            <MoneyIn prefix="NT$" color="#f472b6" value={c.flight} onChange={v=>setCost("flight",v)}/>
          </FieldBlock>
          <FieldBlock label="退佣（台幣）">
            <MoneyIn prefix="NT$" color="#f472b6" value={c.rebate} onChange={v=>setCost("rebate",v)}/>
          </FieldBlock>
        </div>
      </Accordion>

      {/* 利潤 */}
      <Accordion title="利潤結算" accent={pColor} open={open.profit} onToggle={()=>toggle("profit")}>
        {/* Cost breakdown */}
        {[
          {l:"院方成本",rmb:hospital,twd:hospital*r},
          {l:"酒店成本",rmb:hotel,twd:hotel*r},
          {l:"客人藥品",twd:medicine,rmb:r>0?medicine/r:0},
          {l:"機票",twd:flight,rmb:r>0?flight/r:0},
          {l:"退佣",twd:rebate,rmb:r>0?rebate/r:0},
        ].map(({l,twd,rmb})=>(
          <div key={l} style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:10}}>
            <span style={{fontSize:13,color:"#777"}}>{l}</span>
            <div style={{textAlign:"right"}}>
              <div style={{fontFamily:"'DM Mono',monospace",fontSize:12,color:"#666"}}>NT${Math.round(twd).toLocaleString()}</div>
              <div style={{fontFamily:"'DM Mono',monospace",fontSize:11,color:"#444"}}>¥{Math.round(rmb*10)/10}</div>
            </div>
          </div>
        ))}
        <div style={{borderTop:"1px solid #222",paddingTop:12,marginBottom:14,display:"flex",justifyContent:"space-between"}}>
          <span style={{fontSize:12,color:"#555"}}>總成本</span>
          <div style={{textAlign:"right"}}>
            <div style={{fontFamily:"'DM Mono',monospace",fontSize:13,color:"#777"}}>NT${Math.round((hospital+hotel)*r+medicine+flight+rebate).toLocaleString()}</div>
            <div style={{fontFamily:"'DM Mono',monospace",fontSize:11,color:"#444"}}>¥{Math.round((hospital+hotel+(medicine+flight+rebate)/(r||1))*10)/10}</div>
          </div>
        </div>

        {/* TWD Profit */}
        {profitTWD!==null&&(
          <div style={{background:profitTWD>0?"#0a1f14":profitTWD<0?"#1f0a0a":"#141414",borderRadius:14,padding:"14px 16px",marginBottom:10,border:`1px solid ${profitTWD>0?"#1a3a24":profitTWD<0?"#3a1a1a":"#222"}`}}>
            <div style={{fontSize:10,letterSpacing:"0.12em",color:"#555",textTransform:"uppercase",marginBottom:4}}>台幣報價利潤</div>
            <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
              <div style={{fontFamily:"'DM Mono',monospace",fontSize:22,color:profitTWD>0?"#6ee7b7":profitTWD<0?"#f87171":"#888",fontWeight:500}}>
                {fmtProfit(profitTWD,"NT$")}
              </div>
              {parseFloat(record.quoteTWD)>0&&(
                <div style={{fontFamily:"'DM Mono',monospace",fontSize:16,color:profitTWD>0?"#6ee7b7":profitTWD<0?"#f87171":"#888"}}>
                  {((profitTWD/parseFloat(record.quoteTWD))*100).toFixed(1)}%
                </div>
              )}
            </div>
          </div>
        )}

        {/* RMB Profit */}
        {profitRMB!==null&&(
          <div style={{background:profitRMB>0?"#0f1a10":profitRMB<0?"#1a0f0f":"#141414",borderRadius:14,padding:"14px 16px",border:`1px solid ${profitRMB>0?"#1e3020":profitRMB<0?"#301e1e":"#222"}`}}>
            <div style={{fontSize:10,letterSpacing:"0.12em",color:"#555",textTransform:"uppercase",marginBottom:4}}>人民幣報價利潤</div>
            <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
              <div style={{fontFamily:"'DM Mono',monospace",fontSize:22,color:profitRMB>0?"#86efac":profitRMB<0?"#fca5a5":"#888",fontWeight:500}}>
                {fmtProfit(profitRMB,"¥")}
              </div>
              {parseFloat(record.quoteRMB)>0&&(
                <div style={{fontFamily:"'DM Mono',monospace",fontSize:16,color:profitRMB>0?"#86efac":profitRMB<0?"#fca5a5":"#888"}}>
                  {((profitRMB/parseFloat(record.quoteRMB))*100).toFixed(1)}%
                </div>
              )}
            </div>
          </div>
        )}

        {profitTWD===null&&profitRMB===null&&(
          <div style={{textAlign:"center",color:"#3a3a3a",fontSize:13,padding:"16px 0"}}>請先輸入報價</div>
        )}
      </Accordion>
    </div>
  );
}

// ── Reusable components ───────────────────────────────────────
function TopBar({title,onBack}) {
  return (
    <div style={{padding:"52px 20px 16px",borderBottom:"1px solid #141414",display:"flex",alignItems:"center",gap:14,background:"#0a0a0a",position:"sticky",top:0,zIndex:10}}>
      <button className="press" onClick={onBack}
        style={{background:"#141414",border:"1px solid #222",borderRadius:10,color:"#f0ece4",padding:"8px 14px",cursor:"pointer",fontSize:14,fontFamily:"inherit"}}>
        ‹ 返回
      </button>
      <div style={{fontSize:17,fontWeight:700}}>{title}</div>
    </div>
  );
}

function Accordion({title,accent,open,onToggle,badge,children}) {
  return (
    <div style={{background:"#121212",border:"1px solid #1e1e1e",borderRadius:16,overflow:"hidden"}}>
      <button onClick={onToggle}
        style={{width:"100%",display:"flex",alignItems:"center",gap:10,padding:"14px 16px",background:"none",border:"none",cursor:"pointer",fontFamily:"inherit",textAlign:"left"}}>
        <div style={{width:3,height:16,background:accent,borderRadius:2,flexShrink:0}}/>
        <span style={{flex:1,fontSize:12,letterSpacing:"0.15em",textTransform:"uppercase",color:accent,fontWeight:700}}>{title}</span>
        {badge&&<span style={{fontSize:11,background:"#1e1e1e",color:"#888",padding:"2px 8px",borderRadius:6}}>{badge}</span>}
        <span style={{color:"#3a3a3a",fontSize:16,transform:open?"rotate(90deg)":"rotate(0deg)",transition:"transform 0.2s"}}>›</span>
      </button>
      {open&&<div style={{padding:"4px 16px 16px"}}>{children}</div>}
    </div>
  );
}

function Section({children}) {
  return <div style={{background:"#121212",border:"1px solid #1e1e1e",borderRadius:16,padding:"16px"}}>{children}</div>;
}
function SectionLabel({children}) {
  return <div style={{fontSize:11,letterSpacing:"0.14em",textTransform:"uppercase",color:"#666",marginBottom:10}}>{children}</div>;
}
function FieldBlock({label,children}) {
  return (
    <div style={{display:"flex",flexDirection:"column",gap:6}}>
      <span style={{fontSize:11,letterSpacing:"0.1em",textTransform:"uppercase",color:"#555"}}>{label}</span>
      {children}
    </div>
  );
}
function MoneyIn({prefix,color,value,onChange}) {
  return (
    <div style={{display:"flex",background:"#1a1a1a",border:"1px solid #252525",borderRadius:12,overflow:"hidden"}}>
      <span style={{padding:"12px 12px",color,fontFamily:"'DM Mono',monospace",fontSize:12,borderRight:"1px solid #252525",minWidth:40,textAlign:"center",flexShrink:0}}>{prefix}</span>
      <input type="number" min="0" value={value} onChange={e=>onChange(e.target.value)} placeholder="0"
        style={{flex:1,background:"transparent",border:"none",outline:"none",color:"#f0ece4",fontFamily:"'DM Mono',monospace",fontSize:14,padding:"12px 12px"}}/>
    </div>
  );
}
function Tag({color,children}) {
  return <span style={{fontSize:10,color,background:color+"18",padding:"2px 7px",borderRadius:4,letterSpacing:"0.05em"}}>{children}</span>;
}

const INPUT = {background:"#1a1a1a",border:"1px solid #252525",borderRadius:12,color:"#f0ece4",padding:"12px 14px",fontSize:14,outline:"none",width:"100%"};
const BTN_PRIMARY = {width:"100%",background:"#c8a96e",border:"none",borderRadius:16,color:"#0a0a0a",fontWeight:700,fontSize:16,padding:"16px 0",cursor:"pointer",fontFamily:"inherit",boxShadow:"0 4px 20px rgba(200,169,110,0.25)"};
