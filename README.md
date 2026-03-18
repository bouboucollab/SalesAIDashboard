import { useState, useRef, useEffect } from "react";

/* ── tokens ── */
const C = {
  bg:"#0A0A12", s1:"#111118", s2:"#17171F", s3:"#1E1E28",
  b0:"rgba(255,255,255,0.05)", b1:"rgba(255,255,255,0.1)", b2:"rgba(255,255,255,0.18)",
  red:"#E8492E", redD:"rgba(232,73,46,0.15)", redB:"rgba(232,73,46,0.3)",
  green:"#22C97A", greenD:"rgba(34,201,122,0.12)", greenB:"rgba(34,201,122,0.28)",
  amber:"#F0A034", amberD:"rgba(240,160,52,0.1)", amberB:"rgba(240,160,52,0.25)",
  blue:"#4A9EF0", blueD:"rgba(74,158,240,0.1)", blueB:"rgba(74,158,240,0.25)",
  text:"#EAEAF5", muted:"#7A7A90", dim:"#3A3A50",
};

const KF = `
@keyframes spin{from{transform:rotate(0)}to{transform:rotate(360deg)}}
@keyframes pulse{0%,100%{transform:scale(1);opacity:.6}50%{transform:scale(1.5);opacity:0}}
@keyframes fade-up{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}
@keyframes bar-grow{from{width:0}to{width:var(--w)}}
.fu{animation:fade-up .3s ease both}
.fu2{animation:fade-up .3s .08s ease both}
.fu3{animation:fade-up .3s .16s ease both}
`;

/* ── helpers ── */
const card=(x={})=>({background:C.s1,border:`1px solid ${C.b0}`,borderRadius:10,padding:"18px 22px",...x});
const pill=(color,bg,border,x={})=>({display:"inline-block",fontSize:11,padding:"3px 10px",background:bg,border:`1px solid ${border}`,color,borderRadius:5,marginRight:6,marginBottom:6,...x});

const SH=({children})=>(
  <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:14}}>
    <span style={{fontSize:10,letterSpacing:"0.12em",textTransform:"uppercase",color:C.muted,whiteSpace:"nowrap"}}>{children}</span>
    <div style={{flex:1,height:1,background:C.b0}}/>
  </div>
);

const Bar=({v,max=10,color})=>(
  <div style={{height:4,background:"rgba(255,255,255,0.05)",borderRadius:2,marginTop:8,overflow:"hidden"}}>
    <div style={{height:"100%",borderRadius:2,background:color,width:`${Math.min(100,(v/max)*100)}%`,transition:"width 1.1s cubic-bezier(.16,1,.3,1)"}}/>
  </div>
);

const Spinner=()=>(
  <div style={{width:32,height:32,border:`2px solid ${C.red}`,borderTopColor:"transparent",borderRadius:"50%",animation:"spin .7s linear infinite",margin:"0 auto"}}/>
);

/* ── waveform vis ── */
function Waveform({active,audioURL}){
  const [h,setH]=useState(Array(24).fill(8));
  const t=useRef();
  useEffect(()=>{
    if(active){t.current=setInterval(()=>setH(Array.from({length:24},()=>Math.floor(Math.random()*80+8))),130);}
    else{clearInterval(t.current);setH(Array(24).fill(8));}
    return()=>clearInterval(t.current);
  },[active]);
  return(
    <div style={{display:"flex",alignItems:"flex-end",justifyContent:"center",gap:3,height:44,margin:"16px 0"}}>
      {h.map((v,i)=>(
        <div key={i} style={{width:3,borderRadius:2,background:active?C.red:C.dim,height:`${v}%`,transition:"height .12s ease"}}/>
      ))}
    </div>
  );
}

/* ── email tabs ── */
function EmailSequence({emails}){
  const [tab,setTab]=useState(0);
  const tabs=["J+1","J+3","J+7"];
  const colors=[C.green,C.amber,C.blue];
  if(!emails||emails.length===0)return null;
  return(
    <div>
      <div style={{display:"flex",gap:6,marginBottom:12}}>
        {tabs.map((t,i)=>(
          <button key={i} onClick={()=>setTab(i)} style={{
            background:tab===i?colors[i]:"transparent",
            border:`1px solid ${tab===i?colors[i]:C.b1}`,
            color:tab===i?"#fff":C.muted,
            fontSize:11,padding:"5px 14px",borderRadius:5,
            cursor:"pointer",fontFamily:"inherit",fontWeight:tab===i?600:400,
            transition:"all .15s",letterSpacing:"0.05em",
          }}>{t}</button>
        ))}
      </div>
      <div style={{border:`1px solid ${C.b0}`,borderRadius:8,overflow:"hidden"}}>
        <div style={{padding:"11px 16px",borderBottom:`1px solid ${C.b0}`,background:"rgba(0,0,0,0.2)",display:"flex",justifyContent:"space-between",alignItems:"center"}}>
          <span style={{fontSize:12,fontWeight:600,color:colors[tab]}}>
            {emails[tab]?.sujet||`Relance ${tabs[tab]}`}
          </span>
          <span style={{fontSize:10,color:C.muted,letterSpacing:"0.07em",textTransform:"uppercase"}}>{tabs[tab]}</span>
        </div>
        <div style={{padding:"16px 18px",fontSize:12,lineHeight:1.9,color:"#C0C0D8",whiteSpace:"pre-wrap"}}>
          {emails[tab]?.corps||""}
        </div>
      </div>
    </div>
  );
}

/* ── timeline ── */
function Timeline({moments}){
  if(!moments||moments.length===0)return null;
  const dotColor=(d)=>{
    const dl=d.toLowerCase();
    if(dl.includes("objection")||dl.includes("hésit"))return C.red;
    if(dl.includes("accord")||dl.includes("intérêt")||dl.includes("positif"))return C.green;
    return C.amber;
  };
  return(
    <div style={{position:"relative",paddingLeft:20}}>
      <div style={{position:"absolute",left:7,top:8,bottom:8,width:1,background:C.b1}}/>
      {moments.map((m,i)=>(
        <div key={i} style={{display:"flex",gap:14,marginBottom:16,position:"relative"}}>
          <div style={{position:"absolute",left:-20,top:4,width:9,height:9,borderRadius:"50%",background:dotColor(m.description),border:`2px solid ${C.s1}`,flexShrink:0}}/>
          <div style={{minWidth:38,fontSize:10,color:C.muted,fontVariantNumeric:"tabular-nums",paddingTop:1}}>{m.time}</div>
          <div style={{fontSize:12,color:"#C0C0D8",lineHeight:1.6}}>{m.description}</div>
        </div>
      ))}
    </div>
  );
}

/* ══════════════════════════════════════════════
   MAIN
══════════════════════════════════════════════ */
export default function App(){
  const [phase,setPhase]=useState("idle"); // idle|rec|processing|done|err
  const [audioURL,setAudioURL]=useState(null);
  const [audioBlob,setAudioBlob]=useState(null);
  const [transcript,setTranscript]=useState("");
  const [pasteMode,setPasteMode]=useState(false);
  const [result,setResult]=useState(null);
  const [errMsg,setErrMsg]=useState("");
  const [recTime,setRecTime]=useState(0);
  const [activeTab,setActiveTab]=useState("analyse"); // analyse|timeline|emails|coaching

  const recRef=useRef(null);
  const chunksRef=useRef([]);
  const timerRef=useRef(null);
  const fileRef=useRef(null);

  /* timer */
  useEffect(()=>{
    if(phase==="rec"){timerRef.current=setInterval(()=>setRecTime(t=>t+1),1000);}
    else{clearInterval(timerRef.current);if(phase!=="done")setRecTime(0);}
    return()=>clearInterval(timerRef.current);
  },[phase]);

  const fmt=(s)=>`${String(Math.floor(s/60)).padStart(2,"0")}:${String(s%60).padStart(2,"0")}`;

  /* ── record ── */
  const startRec=async()=>{
    try{
      const stream=await navigator.mediaDevices.getUserMedia({audio:true});
      const mr=new MediaRecorder(stream,{mimeType:"audio/webm"});
      chunksRef.current=[];
      mr.ondataavailable=e=>chunksRef.current.push(e.data);
      mr.onstop=()=>{
        const blob=new Blob(chunksRef.current,{type:"audio/webm"});
        setAudioBlob(blob);
        setAudioURL(URL.createObjectURL(blob));
        stream.getTracks().forEach(t=>t.stop());
      };
      mr.start();
      recRef.current=mr;
      setPhase("rec");
    }catch(e){setErrMsg("Accès micro refusé. Autorisez le microphone dans votre navigateur.");setPhase("err");}
  };

  const stopRec=()=>{recRef.current?.stop();setPhase("idle");};

  /* ── file upload ── */
  const onFile=(e)=>{
    const f=e.target.files[0];
    if(!f)return;
    setAudioBlob(f);
    setAudioURL(URL.createObjectURL(f));
  };

  /* ── ANALYZE ── */
  const analyze=async()=>{
    setPhase("processing");
    setResult(null);

    /* Step 1: get transcript — either from paste or from Whisper-style transcription via Claude */
    let finalTranscript=transcript.trim();

    /* If we have an audio blob and no pasted text, use Web Speech or inform user */
    if(!finalTranscript&&audioBlob){
      /* We'll use Web Speech API to transcribe the recorded audio via live mic re-capture,
         OR we fall back to asking Claude to generate a demo analysis */
      finalTranscript="[Audio uploadé — transcription via navigateur non disponible pour les fichiers pré-enregistrés. Utilisez l'enregistrement en direct ou collez la transcription.]";
    }

    if(!finalTranscript){setErrMsg("Enregistrez un appel ou collez une transcription.");setPhase("err");return;}

    const sys=`Tu es un expert commercial B2B senior. Analyse la transcription d'appel et retourne UNIQUEMENT un objet JSON valide (sans backticks, sans texte autour) avec cette structure exacte:
{
  "resume": "résumé 2-3 phrases",
  "score": <1-10>,
  "score_justification": "1 phrase",
  "objections": ["..."],
  "points_forts": ["..."],
  "probabilite_closing": <0-100>,
  "proba_justification": "1 phrase",
  "coaching": "conseil de coaching personnalisé 3-4 phrases",
  "moments": [
    {"time":"00:00","description":"description du moment clé"},
    {"time":"00:00","description":"..."}
  ],
  "emails": [
    {"sujet":"Objet J+1","corps":"Corps email J+1"},
    {"sujet":"Objet J+3","corps":"Corps email J+3"},
    {"sujet":"Objet J+7","corps":"Corps email J+7"}
  ]
}`;

    try{
      const r=await fetch("https://api.anthropic.com/v1/messages",{
        method:"POST",
        headers:{"Content-Type":"application/json"},
        body:JSON.stringify({
          model:"claude-sonnet-4-20250514",
          max_tokens:1000,
          system:sys,
          messages:[{role:"user",content:`Transcription:\n\n${finalTranscript}`}],
        }),
      });
      const d=await r.json();
      const raw=(d.content||[]).map(b=>b.text||"").join("").replace(/```json|```/g,"").trim();
      const parsed=JSON.parse(raw);
      setResult(parsed);
      setTranscript(finalTranscript);
      setPhase("done");
      setActiveTab("analyse");
    }catch(e){
      setErrMsg("Erreur analyse IA. Vérifiez votre connexion.");
      setPhase("err");
    }
  };

  /* ── live speech ── */
  const startLiveSpeech=()=>{
    const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
    if(!SR){setErrMsg("Reconnaissance vocale non supportée — utilisez Chrome/Edge.");setPhase("err");return;}
    const rec=new SR();
    rec.lang="fr-FR";rec.continuous=true;rec.interimResults=true;
    let final="";
    rec.onresult=(e)=>{
      let interim="";
      for(let i=e.resultIndex;i<e.results.length;i++){
        if(e.results[i].isFinal)final+=e.results[i][0].transcript+" ";
        else interim+=e.results[i][0].transcript;
      }
      setTranscript(final+interim);
    };
    rec.onerror=(e)=>{setErrMsg("Erreur micro: "+e.error);setPhase("err");};
    rec.onend=()=>setPhase("idle");
    recRef.current=rec;
    rec.start();
    setPhase("rec");
    setTranscript("");
  };

  const stopLiveSpeech=()=>{recRef.current?.stop();setPhase("idle");};

  const reset=()=>{setPhase("idle");setAudioURL(null);setAudioBlob(null);setTranscript("");setResult(null);setErrMsg("");setRecTime(0);setPasteMode(false);};

  const sc=(v,max=10)=>v/max>=.7?C.green:v/max>=.5?C.amber:C.red;

  const TABS=[
    {id:"analyse",label:"Analyse"},
    {id:"timeline",label:"Timeline"},
    {id:"emails",label:"3 Emails"},
    {id:"coaching",label:"Coaching"},
  ];

  return(
    <>
      <style>{KF}</style>
      <div style={{fontFamily:"'DM Mono','Fira Code',monospace",background:C.bg,minHeight:"100vh",color:C.text}}>

        {/* ── header ── */}
        <div style={{borderBottom:`1px solid ${C.b0}`,padding:"15px 26px",display:"flex",alignItems:"center",gap:14,position:"sticky",top:0,zIndex:20,background:"rgba(10,10,18,0.95)"}}>
          <div style={{width:32,height:32,borderRadius:7,background:C.red,display:"flex",alignItems:"center",justifyContent:"center",fontSize:12,fontWeight:700,color:"#fff"}}>SC</div>
          <div>
            <div style={{fontSize:13,fontWeight:600,letterSpacing:"0.07em",textTransform:"uppercase"}}>Sales Coach AI <span style={{fontSize:10,background:C.redD,border:`1px solid ${C.redB}`,color:C.red,padding:"2px 7px",borderRadius:4,marginLeft:6}}>PRO</span></div>
            <div style={{fontSize:10,color:C.muted}}>Analyse · Timeline · Séquence emails · Coaching</div>
          </div>
          {phase!=="idle"&&phase!=="err"&&(
            <button onClick={reset} style={{marginLeft:"auto",background:"transparent",border:`1px solid ${C.b1}`,color:C.muted,fontSize:10,padding:"5px 12px",borderRadius:5,cursor:"pointer",letterSpacing:"0.08em",textTransform:"uppercase",fontFamily:"inherit"}}>← Nouveau</button>
          )}
        </div>

        <div style={{maxWidth:940,margin:"0 auto",padding:"28px 22px"}}>

          {/* ══ IDLE ══ */}
          {phase==="idle"&&!result&&(
            <div className="fu">
              {/* 3 input methods */}
              <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr",gap:14,marginBottom:28}}>
                {/* Live speech */}
                <button onClick={startLiveSpeech} style={{...card({padding:"22px 18px",cursor:"pointer",textAlign:"center",border:`1px solid ${C.b1}`,background:C.s2}),display:"block",width:"100%",fontFamily:"inherit",color:C.text,transition:"border-color .2s"}}
                  onMouseOver={e=>e.currentTarget.style.borderColor=C.red}
                  onMouseOut={e=>e.currentTarget.style.borderColor=C.b1}>
                  <div style={{fontSize:26,marginBottom:8}}>🎙️</div>
                  <div style={{fontSize:12,fontWeight:600,marginBottom:4}}>Enregistrer</div>
                  <div style={{fontSize:10,color:C.muted}}>Reconnaissance vocale live</div>
                </button>
                {/* File */}
                <button onClick={()=>fileRef.current.click()} style={{...card({padding:"22px 18px",cursor:"pointer",textAlign:"center",border:`1px solid ${C.b1}`,background:C.s2}),display:"block",width:"100%",fontFamily:"inherit",color:C.text,transition:"border-color .2s"}}
                  onMouseOver={e=>e.currentTarget.style.borderColor=C.blue}
                  onMouseOut={e=>e.currentTarget.style.borderColor=C.b1}>
                  <div style={{fontSize:26,marginBottom:8}}>📁</div>
                  <div style={{fontSize:12,fontWeight:600,marginBottom:4}}>Uploader audio</div>
                  <div style={{fontSize:10,color:C.muted}}>+ coller la transcription</div>
                </button>
                {/* Paste */}
                <button onClick={()=>setPasteMode(true)} style={{...card({padding:"22px 18px",cursor:"pointer",textAlign:"center",border:`1px solid ${C.b1}`,background:C.s2}),display:"block",width:"100%",fontFamily:"inherit",color:C.text,transition:"border-color .2s"}}
                  onMouseOver={e=>e.currentTarget.style.borderColor=C.amber}
                  onMouseOut={e=>e.currentTarget.style.borderColor=C.b1}>
                  <div style={{fontSize:26,marginBottom:8}}>📋</div>
                  <div style={{fontSize:12,fontWeight:600,marginBottom:4}}>Coller texte</div>
                  <div style={{fontSize:10,color:C.muted}}>Transcription existante</div>
                </button>
              </div>
              <input ref={fileRef} type="file" accept="audio/*" style={{display:"none"}} onChange={onFile}/>

              {/* Audio player */}
              {audioURL&&(
                <div style={{...card({marginBottom:18,padding:"14px 18px"})}}>
                  <div style={{fontSize:10,color:C.muted,letterSpacing:"0.1em",textTransform:"uppercase",marginBottom:10}}>Audio chargé</div>
                  <audio controls src={audioURL} style={{width:"100%",height:36,filter:"invert(0)"}}/>
                </div>
              )}

              {/* Paste textarea */}
              {(pasteMode||audioURL)&&(
                <div style={{marginBottom:18}}>
                  <div style={{fontSize:10,color:C.muted,letterSpacing:"0.1em",textTransform:"uppercase",marginBottom:8}}>
                    {audioURL?"Transcription (optionnelle — ou collez-la ici)":"Transcription"}
                  </div>
                  <textarea value={transcript} onChange={e=>setTranscript(e.target.value)}
                    placeholder="Collez ou saisissez la transcription de l'appel..."
                    style={{width:"100%",minHeight:110,background:C.s2,border:`1px solid ${C.b1}`,borderRadius:8,color:C.text,padding:"12px 15px",fontSize:12,fontFamily:"inherit",resize:"vertical",outline:"none",boxSizing:"border-box",lineHeight:1.7}}
                    onFocus={e=>e.target.style.borderColor=C.b2}
                    onBlur={e=>e.target.style.borderColor=C.b1}
                  />
                </div>
              )}

              {(pasteMode||audioURL||transcript)&&(
                <button onClick={analyze} disabled={!transcript.trim()&&!audioBlob} style={{
                  background:transcript.trim()||audioBlob?C.red:C.dim,color:"#fff",border:"none",
                  padding:"11px 26px",borderRadius:6,fontSize:12,fontWeight:600,
                  cursor:transcript.trim()||audioBlob?"pointer":"default",
                  letterSpacing:"0.07em",textTransform:"uppercase",fontFamily:"inherit",transition:"background .2s",
                }}>⚡ Analyser l'appel</button>
              )}
            </div>
          )}

          {/* ══ RECORDING ══ */}
          {phase==="rec"&&(
            <div className="fu" style={{textAlign:"center"}}>
              <div style={{...card({display:"inline-block",minWidth:340,padding:"28px 36px"})}}>
                <div style={{display:"flex",alignItems:"center",justifyContent:"center",gap:9,marginBottom:4}}>
                  <div style={{width:7,height:7,borderRadius:"50%",background:C.red,animation:"pulse 1s ease infinite"}}/>
                  <span style={{fontSize:11,color:C.red,letterSpacing:"0.1em",textTransform:"uppercase"}}>Enregistrement</span>
                  <span style={{fontSize:11,color:C.muted,fontVariantNumeric:"tabular-nums"}}>{fmt(recTime)}</span>
                </div>
                <Waveform active/>
                <div style={{fontSize:12,color:C.muted,minHeight:60,textAlign:"left",lineHeight:1.7,padding:"10px 14px",background:"rgba(0,0,0,0.2)",borderRadius:6,marginBottom:18,maxHeight:120,overflow:"auto"}}>
                  {transcript||<span style={{color:C.dim,fontStyle:"italic"}}>En attente de parole…</span>}
                </div>
                <button onClick={stopLiveSpeech} style={{background:"transparent",border:`1px solid ${C.red}`,color:C.red,padding:"9px 26px",borderRadius:6,fontSize:12,fontWeight:600,cursor:"pointer",letterSpacing:"0.07em",textTransform:"uppercase",fontFamily:"inherit"}}>
                  ⏹ Terminer
                </button>
              </div>
              {transcript&&(
                <div style={{marginTop:18}}>
                  <button onClick={analyze} style={{background:C.red,color:"#fff",border:"none",padding:"10px 24px",borderRadius:6,fontSize:12,fontWeight:600,cursor:"pointer",letterSpacing:"0.07em",textTransform:"uppercase",fontFamily:"inherit"}}>
                    ⚡ Analyser maintenant
                  </button>
                </div>
              )}
            </div>
          )}

          {/* ══ PROCESSING ══ */}
          {phase==="processing"&&(
            <div className="fu" style={{textAlign:"center"}}>
              <div style={{...card({display:"inline-block",minWidth:320,padding:"36px 44px"})}}>
                <Spinner/>
                <div style={{fontSize:13,marginTop:18,marginBottom:6}}>Analyse complète en cours…</div>
                <div style={{fontSize:10,color:C.muted,letterSpacing:"0.08em",textTransform:"uppercase"}}>Score · Timeline · 3 Emails · Coaching</div>
              </div>
            </div>
          )}

          {/* ══ ERROR ══ */}
          {phase==="err"&&(
            <div className="fu" style={{...card({borderColor:C.redB,padding:"24px 28px"})}}>
              <div style={{color:C.red,fontSize:13,marginBottom:14}}>⚠ {errMsg}</div>
              <button onClick={reset} style={{background:C.red,color:"#fff",border:"none",padding:"8px 18px",borderRadius:6,fontSize:11,fontWeight:600,cursor:"pointer",fontFamily:"inherit"}}>Réessayer</button>
            </div>
          )}

          {/* ══ RESULTS ══ */}
          {phase==="done"&&result&&(
            <div>
              {/* KPI row */}
              <div className="fu" style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr",gap:14,marginBottom:20}}>
                <div style={card()}>
                  <div style={{fontSize:10,color:C.muted,letterSpacing:"0.12em",textTransform:"uppercase",marginBottom:8}}>Score</div>
                  <div style={{fontSize:32,fontWeight:700,color:sc(result.score),lineHeight:1}}>{result.score}<span style={{fontSize:13,color:C.dim}}>/10</span></div>
                  <Bar v={result.score} max={10} color={sc(result.score)}/>
                  <div style={{fontSize:11,color:C.muted,marginTop:8,lineHeight:1.5}}>{result.score_justification}</div>
                </div>
                <div style={card()}>
                  <div style={{fontSize:10,color:C.muted,letterSpacing:"0.12em",textTransform:"uppercase",marginBottom:8}}>Closing</div>
                  <div style={{fontSize:32,fontWeight:700,color:sc(result.probabilite_closing,100),lineHeight:1}}>{result.probabilite_closing}<span style={{fontSize:13,color:C.dim}}>%</span></div>
                  <Bar v={result.probabilite_closing} max={100} color={sc(result.probabilite_closing,100)}/>
                  <div style={{fontSize:11,color:C.muted,marginTop:8,lineHeight:1.5}}>{result.proba_justification}</div>
                </div>
                <div style={card()}>
                  <div style={{fontSize:10,color:C.muted,letterSpacing:"0.12em",textTransform:"uppercase",marginBottom:8}}>Objections</div>
                  <div style={{fontSize:32,fontWeight:700,color:C.amber,lineHeight:1}}>{(result.objections||[]).length}<span style={{fontSize:13,color:C.dim}}> détectées</span></div>
                  <div style={{marginTop:12}}>
                    {(result.objections||[]).slice(0,2).map((o,i)=><span key={i} style={pill(C.red,C.redD,C.redB)}>{o}</span>)}
                    {(result.objections||[]).length>2&&<span style={{fontSize:10,color:C.muted}}>+{(result.objections||[]).length-2}</span>}
                  </div>
                </div>
              </div>

              {/* Tab nav */}
              <div className="fu2" style={{display:"flex",gap:6,marginBottom:18,borderBottom:`1px solid ${C.b0}`,paddingBottom:0}}>
                {TABS.map(t=>(
                  <button key={t.id} onClick={()=>setActiveTab(t.id)} style={{
                    background:"transparent",border:"none",
                    borderBottom:`2px solid ${activeTab===t.id?C.red:"transparent"}`,
                    color:activeTab===t.id?C.text:C.muted,
                    fontSize:12,padding:"8px 16px",cursor:"pointer",
                    fontFamily:"inherit",letterSpacing:"0.05em",
                    transition:"color .15s",marginBottom:-1,
                  }}>{t.label}</button>
                ))}
              </div>

              {/* Tab: Analyse */}
              {activeTab==="analyse"&&(
                <div className="fu">
                  <div style={{...card({marginBottom:16})}}>
                    <SH>Résumé</SH>
                    <p style={{fontSize:13,color:"#C8C8DC",lineHeight:1.85,margin:0}}>{result.resume}</p>
                  </div>
                  <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:14}}>
                    <div style={card()}>
                      <SH>Objections</SH>
                      {(result.objections||[]).map((o,i)=><span key={i} style={pill(C.red,C.redD,C.redB)}>{o}</span>)}
                    </div>
                    <div style={card()}>
                      <SH>Points forts</SH>
                      {(result.points_forts||[]).map((p,i)=><span key={i} style={pill(C.green,C.greenD,C.greenB)}>{p}</span>)}
                    </div>
                  </div>
                </div>
              )}

              {/* Tab: Timeline */}
              {activeTab==="timeline"&&(
                <div className="fu" style={card()}>
                  <SH>Moments clés de l'appel</SH>
                  <Timeline moments={result.moments}/>
                  {(!result.moments||result.moments.length===0)&&(
                    <div style={{fontSize:12,color:C.muted}}>Aucun moment clé détecté.</div>
                  )}
                </div>
              )}

              {/* Tab: Emails */}
              {activeTab==="emails"&&(
                <div className="fu" style={card()}>
                  <SH>Séquence de relance</SH>
                  <EmailSequence emails={result.emails}/>
                </div>
              )}

              {/* Tab: Coaching */}
              {activeTab==="coaching"&&(
                <div className="fu">
                  <div style={{...card({marginBottom:16,borderColor:C.amberB})}}>
                    <SH>Conseil de coaching personnalisé</SH>
                    <p style={{fontSize:13,color:"#C8C8DC",lineHeight:1.9,margin:0}}>{result.coaching}</p>
                  </div>
                  <div style={card()}>
                    <SH>Transcription</SH>
                    <div style={{fontSize:12,color:C.muted,lineHeight:1.8,whiteSpace:"pre-wrap",maxHeight:280,overflow:"auto"}}>{transcript}</div>
                  </div>
                </div>
              )}
            </div>
          )}

        </div>
      </div>
    </>
  );
}
