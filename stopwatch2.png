var timerMap = new Map();
var completionSequenceArr = [];
var endOfTime = 0;
var msecsDelay = 8;
var secsDelay = 1000;
var minsDelay = 1000 * 60;
var hrsDelay = 1000 * 60 * 60;

var toggleState = 0;
var defaultHeaderColor = randomRGBWithinLimits(0,90,0,80,0,70);
var defaultContentColor = randomRGBWithinLimits(0,90,0,80,0,70);
var defaultBackgroundColor = randomRGBWithinLimits(10,95,95,190,200,250);
var defaultForegroundColor = randomRGBWithinLimits(170,250,225,255,100,200); 

var dateAndTimeInfoStatus = true;



function defineStopWatchTimerPanel() {
    
    var stopwatchContainer = document.createElement("div");
    stopwatchContainer.id = `stopwatchContainer`;
    stopwatchContainer.style = `margin:20% auto 0 auto;width:60%;
                      position:sticky;top:0; display: block;
                      font-family: sans-serif; padding: 5px 10px;
                       background: inherit;
                      border-color: transparent;
                      border-bottom-width: 0;
                      border-top-width: 0;
                      border-left-width: 0;
                      border-right-width: 0;
                      border-style: solid;
                      display:flex;flex-direction:column;
                      background: transparent;
                      `;

    var timerArrayDiv = document.createElement("div");
    timerArrayDiv.id = `timerArray`;
    timerArrayDiv.style = `margin:auto;color:white;
                      background: ${defaultForegroundColor};
                      display:flex;
                      font-family: sans-serif; 
                      display:flex;flex-direction:row;
                      align-items: center;
                      justify-content: center; width: 100%;
                      `;
    
    var hrsDiv = document.createElement("div");
    hrsDiv.id = `hrsDiv`;
    hrsDiv.style = `padding: 2px;`;
    hrsDiv.innerHTML = "00";
    timerArrayDiv.append(hrsDiv);

    var sptr1Div = document.createElement("div");
    sptr1Div.id = `sp1Div`;
    sptr1Div.style = `padding: 2px;`;
    sptr1Div.innerHTML = ":";
    timerArrayDiv.append(sptr1Div);

    var minsDiv = document.createElement("div");
    minsDiv.id = `minsDiv`;
    minsDiv.style = `padding: 2px;`;
    minsDiv.innerHTML = "00";
    timerArrayDiv.append(minsDiv);
    
    var sptr2Div = document.createElement("div");
    sptr2Div.id = `sptr2Div`;
    sptr2Div.style = `padding: 2px;`;
    sptr2Div.innerHTML = ":";
    timerArrayDiv.append(sptr2Div);

    var secsDiv = document.createElement("div");
    secsDiv.id = `secsDiv`;
    secsDiv.style = `padding: 2px;`;
    secsDiv.innerHTML = "00";
    timerArrayDiv.append(secsDiv);

    var sptr3Div = document.createElement("div");
    sptr3Div.id = `sptr3Div`;
    sptr3Div.style = `padding: 2px;`;
    sptr3Div.innerHTML = ":";
    timerArrayDiv.append(sptr3Div);

    var msecsDiv = document.createElement("div");
    msecsDiv.id = `msecsDiv`;
    msecsDiv.style = `padding: 2px;`;
    msecsDiv.innerHTML = "00";
    timerArrayDiv.append(msecsDiv);


    var sptr4Div = document.createElement("div");
    sptr4Div.id = `sptr3Div`;
    sptr4Div.style = `padding: 2px;`;
    sptr4Div.innerHTML = " ";
    timerArrayDiv.append(sptr4Div);


    var toggleDiv = document.createElement("div");
    toggleDiv.id = `toggleDiv`;
    toggleDiv.className = `btnClass`;
    toggleDiv.style = `margin: auto 2%; padding: 0 5px; background:${defaultForegroundColor}; color:white;
                      border: 2px dotted transparent;cursor:pointer;
                      `;
    //toggleDiv.innerHTML = "Toggle";
    toggleDiv.innerHTML = toggleState == 1 ? "Stop" : "Start";
    toggleDiv.onclick = (e) => { 
        
        if(toggleState == 1) { 
            toggleState = 0;
        } else {
            toggleState = 1 
        }; 
        toggleDiv.innerHTML = toggleState === 1 ? "Stop" : "Start"; 
        // console.log("toggleState: ",toggleState);
        if(toggleState === 1) {
            startTimer();
        } else {
            stopStopWatchTimer();
        }
        
    };

    
    timerArrayDiv.append(toggleDiv);
    //timerArrayDiv.append(defineDateAndTimeInfoPanel());
    stopwatchContainer.append(timerArrayDiv);
    document.body.append(stopwatchContainer);

    var timerStopsArrayDiv = document.createElement("div");
    timerStopsArrayDiv.id = `timerStopsArrayDiv`;
    timerStopsArrayDiv.style = `margin:auto;width:60%;
                        margin: auto;
                        width: 60%;
                        color: white;
                        display: flex;
                        flex-direction: column;
                        overflow: scroll;
                        height: 45%;
                        font-family: sans-serif;
                        padding: 5px 10px;
                        font-size: 20px;
                        font-weight: 100;
                        flex-wrap: nowrap;
                        align-content: center;
                        justify-content: flex-start;
                        align-items: flex-start;
                        scrollbar-width: none;
                        `;
    document.body.append(timerStopsArrayDiv);

    document.body.style.background = `linear-gradient(89deg, #606060, ${defaultBackgroundColor})`;
    document.body.style.fontSize = devicePixelRatio * 24;
    
}







async function startTimer() {
    var msecsDiv = document.getElementById("msecsDiv");
    var secsDiv = document.getElementById("secsDiv");
    var minsDiv = document.getElementById("minsDiv");
    var hrsDiv = document.getElementById("hrsDiv");

    var i=0;
    var cmsecsVal = 0;
    var csecsVal = 0;
    var cminsVal = 0;
    var chrsVal = 0;
    
    // 86400000
    while(i < 8640000) {

        if(toggleState == 0){
            stopStopWatchTimer();
            break;
        }

        msecsDiv.innerHTML = cmsecsVal < 10 ? "0"+cmsecsVal : cmsecsVal;
        cmsecsVal +=1;
        if(cmsecsVal == 100) {
            cmsecsVal = 0;
        }
        

        if( i % 100 == 0) {
            secsDiv.innerHTML = csecsVal < 10 ? "0"+csecsVal : csecsVal;
            csecsVal +=1;
            if(csecsVal == 60) {
                csecsVal = 0;
            }
        }

        if( i % (100 * 60) == 0) {
            minsDiv.innerHTML = cminsVal < 10 ? "0"+cminsVal : cminsVal;
            cminsVal +=1;
            if(cminsVal == 60) {
                cminsVal = 0;
            }
        }
        
        if( i % (100 * 60 * 60) == 0) {
            hrsDiv.innerHTML = chrsVal < 10 ? "0"+chrsVal : chrsVal;
            chrsVal +=1;
            if(chrsVal == 24) {
                chrsVal = 0;
            }
            
            //console.log(`${i} :: ${hrsDiv.innerHTML}:${minsDiv.innerHTML}:${secsDiv.innerHTML}:${msecsDiv.innerHTML}`);
        }

        await delay(0);
        
        i+=1;
        
    }
    

}




async function stopStopWatchTimer() {
    //console.log("stop stop watch timer: ");
    //console.log(timerMap);

    var msecsDiv = document.getElementById("msecsDiv");
    var secsDiv = document.getElementById("secsDiv");
    var minsDiv = document.getElementById("minsDiv");
    var hrsDiv = document.getElementById("hrsDiv");

    if(parseFloat(msecsDiv.innerHTML) <= 0){
        return;
    }

    var timerStopsArrayDiv = document.getElementById("timerStopsArrayDiv");
    var timerStopsArrayDivNodesLen = timerStopsArrayDiv.childNodes.length;


    var timerStopsPanelRow = document.createElement("div");
    timerStopsPanelRow.style = `margin:auto; width:400px; display:flex;padding: 5px 10px;`;
    
    var timerStopsPanelRowCountDiv = document.createElement("div");
    timerStopsPanelRowCountDiv.style = `width:100%;width:10%;display:flex;font-size:16px;vertical-align:middle;padding:inherit;`;
    timerStopsPanelRowCountDiv.innerHTML = (timerStopsArrayDivNodesLen + 1) + ". ";
    

    var timeCoveredDiv = document.createElement("div");
    timeCoveredDiv.id = `timeCoveredDiv_${randomText(8)}`;
    timeCoveredDiv.style = `width:100%; height:50px; color:white; display:flex
                            border: 2px dotted transparent;`;

    
    timeCoveredDiv.innerHTML = hrsDiv.innerHTML+":"+minsDiv.innerHTML+":"+secsDiv.innerHTML+":"+msecsDiv.innerHTML;

    timerStopsArrayDiv.scrollTop = 2000;

    timerStopsPanelRow.append(timerStopsPanelRowCountDiv);
    timerStopsPanelRow.append(timeCoveredDiv);
    
    timerStopsArrayDiv.append(timerStopsPanelRow);

    hrsDiv.innerHTML = "00";
    minsDiv.innerHTML = "00";
    secsDiv.innerHTML = "00";
    msecsDiv.innerHTML = "00";
    toggleDiv.innerHTML = "Start"; 
    
}




debugLogInd = true;
defineStopWatchTimerPanel(); 
