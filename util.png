

var debugLogInd = false;
function debugLog(...messages) {
    if(debugLogInd) {
        console.log(messages);
    }
}


function numArray(startVal, endVal, incDec, incVal) {

	var numArray = [];
	
	if(Math.abs(incDec) != 1){
		throw new Error("numArray: invalid parameters: incDec");
	}

	if(incDec == 1){
		
		if(min == undefined || max == undefined || min > max || incVal > max){
			throw new Error("numArray: invalid parameters");
		}

		for(var i=startVal; i<=endVal; i+=incVal) {
			numArray.push(i);
		}
		
	} else if(incDec == -1){
		
		if(min == undefined || max == undefined || min < max || incVal < max){
			throw new Error("numArray: invalid parameters");
		}

		for(var i=startVal; i>=endVal; i-=incVal) {
			numArray.push(i);
		}
		
	}
	
	return numArray;
	
}

function append(mainArr, appendText){

	var finalArr = [];
	for(item of mainArr) {
		finalArr.push(appendText+item);
	}

	return finalArr;
}


function replace(mainArr, targetText, replacementText){

	var finalArr = [];
	for(item of mainArr) {
		if(item.includes(targetText)){
			finalArr.push(item.replace(targetText, replacementText));
		}
	}

	return finalArr;
}


function hasItem(arr, item) {
	for(var i=0; i<arr.length; i++){
		if(arr[i] == item) {
			return true;
		}
	}

	return false;
}

function minValOfArray(arr) {

	var minVal = arr[0];
	for(var i=0; i<arr.length; i++){
		if(arr[i] < minVal) {
			minVal = arr[i];
			//maxValIx = i;
		}
	}

	return minVal;
}

function maxValOfArray(arr) {

	var maxVal = arr[0];
	var maxValIx = 0;
	for(var i=0; i<arr.length; i++){
		if(arr[i] > maxVal) {
			maxVal = arr[i];
			maxValIx = i;
		}
	}

	return maxVal;
}

function indexOfMaxValOfArray(arr) {

	var maxVal = arr[0];
	var maxValIx = 0;
	for(var i=0; i<arr.length; i++){
		if(arr[i] > maxVal) {
			maxVal = arr[i];
			maxValIx = i;
		}
	}

	return maxValIx;
}



function shuffle(mainArr) {

    var totalSize = mainArr.length - 1;

    var cuts = 0;
    while (cuts == 0) {
        cuts = parseInt(Math.random() * totalSize);
    }

    var cascadeFactor = totalSize;
    var cascades = 0;
    while (cascades == 0) {
        cascades = parseInt(Math.random() * cascadeFactor);
    }

    while (cuts > 0) {
        mainArr = doShuffle(mainArr, cascades);
        cuts--;
    }

    return mainArr;

}

function doShuffle(currentArr, cascades) {

    try {

        var maxIndex = currentArr.length - 1; 
        var finalCutArr = [];
        var cutAt = parseInt(Math.random() * maxIndex);

        if (cutAt > maxIndex) {
            cutAt = parseInt(Math.random() * maxIndex / 2);
        }

        if (cutAt + cascades > maxIndex) {
            cascades = 1;
        }

        if (cascades < maxIndex) {
            // var cutAtCopy = cutAt;
            for (var x = 0; x < cascades; x++) {

                if (cutAt > maxIndex) {
                    cutAt = maxIndex - cutAt;
                }

                finalCutArr.push(currentArr[cutAt]);
                currentArr = removeFrom(currentArr, cutAt);
            }

        }

        var appendAt = parseInt(Math.random() * maxIndex / 2);
        while (cutAt == appendAt) {
            appendAt = parseInt(Math.random() * maxIndex / 2);
        }

        for (var x = 0; x < finalCutArr.length; x++, appendAt++) {

            if(appendAt > currentArr.length - 1) {
                currentArr.push(finalCutArr[x]);
            } else {
                currentArr = addAt(currentArr, appendAt, finalCutArr[x]);
            }
            
        }

    } catch (error) {
        throw new Error(error,currentArr, appendAt, finalCutArr[x]);
    }


    return currentArr;
}


function addAt(mainArr, targetIndex, item) {

    var mainArrInc = [];

    if (targetIndex < 0 || targetIndex > mainArr.length - 1) {
        throw new Error("Invalid index for method addAt");
    }

    // if (targetIndex > mainArr.length - 1) {
    //     targetIndex = mainArr.length - 1;
    // }

    var itemAddedInd = 0;
    for (var i = 0, pi = 0; i < mainArr.length; i++, pi++) {
        if (i == targetIndex) {
            mainArrInc[pi] = item;
            ++pi;
            ++itemAddedInd;
        }
        mainArrInc[pi] = mainArr[i];
    }

    if (itemAddedInd == 0) {
        mainArrInc[mainArrInc.length - 1] = item;
    }

    return mainArrInc;

}



function removeFrom(mainArr, ti) {

	var finalArr = [];
	for (var i = 0; i < mainArr.length; i++) {

		if (i == ti) {
			continue;
		} else {
			finalArr.push(mainArr[i]);
		}
	}

	return finalArr;
}

function remove(mainArr, item) {

	var finalArr = [];
	for (var i = 0; i < mainArr.length; i++) {

		if (mainArr[i] == item) {
			continue;
		} else {
			finalArr.push(mainArr[i]);
		}
	}

	return finalArr;
}



class SortedSet {

	sortedSet = [];
	//sortedSet = new Set();

	constructor(){
		return this;
	}
	
	add(item) {
		
		if(hasItem(this.sortedSet, item)){
			return;
		} else {

			if(this.sortedSet.length == 0){
				this.sortedSet.push(item);
				return;
			}

			for(var i=0; i<this.sortedSet.length; i++){
				if(item < this.sortedSet[i]) {
					this.sortedSet = addAt(this.sortedSet, i, item);
					return;
				} else if(item == this.sortedSet[i]) {
					return;
				} 
			}

			this.sortedSet.push(item);

		}
		
	}
} 



function parseBoolean(text) { 

	text = text.replaceAll(' ','').toLowerCase();
	if(text.includes(false)){
		return false;
	} else if(text.includes(true)){
		return true;
	}
}




function padZeros(num, padCount) {
	var numStr = num+"";
	var ix=0;
	while(ix!=padCount){
		numStr+='0';
		ix+=1;
	}

	var res = (numStr);
	return res;
}



function randomText(textLen) {
    var chars = "qwertyuiopasdfghjklmnbvcxz";
    const numbers = "0987612345";
    const charsUpper = chars.toUpperCase();
    const charsSetStr = chars+numbers+charsUpper;
    const charsSetArr = Array.from(charsSetStr);
    var charFArr = [];

    const textLenInst = parseInt(randomWithinLimits(5,textLen)); 
    for(var i=0; i<textLenInst; i++) {
        var currCharIx = parseInt(randomWithinLimits(parseInt(charsSetStr.length/2), charsSetStr.length));
        charFArr.push(charsSetArr[currCharIx]);
    }

    return charFArr.join("");

}


const delay = (delayDuration) => new Promise(r => {
	setTimeout(r,delayDuration);
});

const delayWithinRange = (minDuration,maxDuration) => new Promise(r => {
	var validDuration = randomWithinRange(minDuration,maxDuration);
	//this.timechase+=validDuration;
	setTimeout(r,validDuration);
});

const renderNow = (component) => new Promise(r => {component.offsetHeight; setTimeout(r,0)});

const randomWithinLimits0 = (min,max) => {
    var validNum = 0;
    var lix = 0;
    while(validNum < min) {
        validNum = parseInt(Math.random()*max);
        lix+=1;

        if(lix > 200){
            throw new Error("unable to find a valid number");
        }
    }
    return validNum;
}



const randomWithinLimits = (min,max) => {

	if(max < min){
        throw new Error("invalid parameters");
    }

	if(min <= 0){
		min = 1;
	}
	
    var validNum = 0;
	var dist = max - min;

	var ix = 0;
	var invalidNumSet_min = new SortedSet();
	var invalidNumSet_max = new SortedSet();
    while(validNum < min || validNum > max) {

		var r = Math.random();
		validNum = parseInt(r * max);

		if(validNum < min || validNum > max) {
			var minp = min/max;

			var r1;
			if(minp > 0.5){
				validNum = parseInt(minp * (max));
			} else {
				r1 = 1 - r;
				validNum = parseInt(r1 * (max));
			}
		}
		
		if(validNum < min) {
			invalidNumSet_min.add(new Map()
							  .set('op', validNum)
							  .set('r', r)
							  .set('r1', r1));
		}

		if(validNum > max) {
			invalidNumSet_max.add(new Map()
							  .set('op', validNum)
							  .set('r', r)
							  .set('r1', r1)
							 );
		}
		
       ix+=1;
    }

	if(ix>1){
		console.log("rerunsat:", ix, "invalidNumSet_min: ", 
				invalidNumSet_min, "invalidNumSet_max", invalidNumSet_max);
	}
    return validNum;
}



// const randomWithinLimits_ = (min,max) => {

// 	if(max < min){
//         throw new Error("invalid parameters");
//     }
	
//     var validNum = 0;
// 	var dist = max - min;


// 	if(dist <= 5){
// 		return shuffle(numArray(min,max,1,1))[2];
// 	}

// 	var ix = 0;
// 	var invalidNumSet_min = new Set();
// 	var invalidNumSet_max = new Set();
//     while(validNum < min || validNum > max) {
//         validNum = parseInt(Math.random() * max);

// 		if(validNum < min){
// 			var x = parseInt(Math.random() * (dist+1));
// 			validNum += x;
// 		}

// 		//imp:ext
// 		if(validNum < min) {
// 			validNum+=min;
// 		}

// 		if(validNum < min) {
// 			invalidNumSet_min.add(new Map()
// 							  .set('op', validNum)
// 							  .set('x', x)
// 							 );
// 		}

// 		if(validNum > max) {
// 			invalidNumSet_max.add(new Map()
// 							  .set('op', validNum)
// 							  .set('x', x)
// 							 );
// 		}

		
		
//        ix+=1;
//     }

// 	if(ix>1){
// 		console.log("rerunsat:", ix, "invalidNumSet_min: ", 
// 				invalidNumSet_min, "invalidNumSet_max", invalidNumSet_max);
// 	}
//     return validNum;
// }



function randomRGB() {
	var red = Math.random() * 255;
	var green = Math.random() * 255;
	var blue = Math.random() * 255;

	return `rgb(${red},${green},${blue})`;
}


function randomRGB(rlimit,glimit,blimit) {

	if(rlimit < 0 || rlimit > 255 ||
	   glimit < 0 || glimit > 255 ||
	   blimit < 0 || blimit > 255 ) {
		throw new Error("invalid rgb limit");
	   }

	
	var red = Math.random() * rlimit;
	var green = Math.random() * glimit;
	var blue = Math.random() * blimit;

	return `rgb(${red},${green},${blue})`;
}


function randomRGBWithinLimits(rlimitmin, rlimitmax, glimitmin, glimitmax, blimitmin, blimitmax) {

	if(rlimitmin < 0 || rlimitmin > rlimitmax || rlimitmax > 255 ||
	   glimitmin < 0 || glimitmin > glimitmax || glimitmax > 255 ||
	   blimitmin < 0 || blimitmin > blimitmax || blimitmax > 255 ) {
		throw new Error("invalid rgb limit");
	}

	var red = randomWithinLimits(rlimitmin, rlimitmax);
	var green = randomWithinLimits(glimitmin, glimitmax);
	var blue = randomWithinLimits(blimitmin, blimitmax);

	return `rgb(${red},${green},${blue})`;
}


function getKeyIndexOfPropertyOfObject(obj,property) {

	var classkeys = Reflect.ownKeys(obj);
	for(var i=0; i< classkeys.length; i++) {
		if(classkeys[i] === property){
			return i;
		}
	}

	throw new Error("invalid object property");
        
}


function update(mainArr, targetObj, targetObjEquatingProperty) {

    if(mainArr === undefined || targetObj === undefined || targetObjEquatingProperty === undefined){
        throw new Error("invalid parameters");
    } 

    if(targetObj instanceof Map) {
        
    } else if(targetObj instanceof Object) {
        var keyIndex = getKeyIndexOfPropertyOfObject(targetObj, targetObjEquatingProperty);
    }
    

    var finalArr = [];
    for(var currentObj of mainArr) {

        if(currentObj instanceof Map) {

            if(currentObj.get(targetObjEquatingProperty) === targetObj.get(targetObjEquatingProperty)) {
                finalArr.push(targetObj);
            } else {
                finalArr.push(currentObj);
            }
            
        } else if(currentObj instanceof Object) {
            
            if(Object.values(currentObj)[keyIndex] === Object.values(targetObj)[keyIndex]){
                finalArr.push(targetObj);
            } else {
                finalArr.push(currentObj);
            }
        } else {

			
		}
        
    }

    return finalArr;
    
}



function updateProgressive(mainArr, targetObj, targetObjEquatingProperty) {

    if(mainArr === undefined || targetObj === undefined || targetObjEquatingProperty === undefined){
        throw new Error("invalid parameters");
    } 

    if(targetObj instanceof Map) {
        
    } else if(targetObj instanceof Object) {
        var keyIndex = getKeyIndexOfPropertyOfObject(targetObj, targetObjEquatingProperty);
    }
    
	var updateIx = 0;
    var finalArr = [];
    for(var currentObj of mainArr) {

        if(currentObj instanceof Map) {

            if(currentObj.get(targetObjEquatingProperty) === targetObj.get(targetObjEquatingProperty)) {
                finalArr.push(targetObj);
				updateIx+=1;
            } else {
                finalArr.push(currentObj);
            }
            
        } else if(currentObj instanceof Object) {
            
            if(Object.values(currentObj)[keyIndex] === Object.values(targetObj)[keyIndex]){
                finalArr.push(targetObj);
				updateIx+=1;
            } else {
                finalArr.push(currentObj);
            }
        } else {

			
		}
        
    }

	if(updateIx < 1){
		finalArr.push(targetObj);
	}

    return finalArr; 
    
}


function definePtrDisplaceInfo() {

	var ptrDisplaceInfoDiv = document.createElement("div");
	ptrDisplaceInfoDiv.id = `ptrDisplaceInfo`;
	ptrDisplaceInfoDiv.style = `position:absolute; display:block; padding:0;
	bottom:2%;right:2%;
	`;
	
	var objectX = document.createElement("p");
	objectX.style.fontSize = `8.4px`;
	objectX.style.margin = `10px`;
	objectX.id = 'objectX';
	var objectY = document.createElement("p");
	objectY.style.fontSize = `8.4px`;
	objectY.style.margin = `10px`;
	objectY.id = 'objectY';

	ptrDisplaceInfoDiv.append(objectX);
	ptrDisplaceInfoDiv.append(objectY);

	return ptrDisplaceInfoDiv;
}


function flattenDomNodes(mainNodeArr) {
	var flList = [];
	var eol = 0;
	var currNodeIx = -1;
	var ix = 0;
	while(eol == 0) {
		
		for(currNode of mainNodeArr) {

			if(!hasItem(flList,currNode)){
				flList.push(currNode);
			}
			
		}

		currNodeIx += 1;
		if(currNodeIx < flList.length) {

			try { 
			
				if(flList[currNodeIx].childNodes == undefined) {
					continue;
				}

			} catch (error) {
				console.log(error);
			}
			
			mainNodeArr = flList[currNodeIx].childNodes;
		} else {
			eol = 1;
		}
	
		if(ix > 100){
			console.log("flattenDomNodes: breaking before actual depth reach");
			break;
		}

		ix+=1;
	}

	return flList;
}


function domSearch(infoMap) {

	var nodeList = infoMap.get('nodeList');

	var flList = [];
	var nodeList2 = [];
	var eol = 0;
	var ix = 0;
	var mainNode = nodeList;
	
	var fltList = flattenDomNodes(nodeList);
	//console.log("eos",flList.length);
	var finalSet = new Set();
	for(currNode of fltList) {

		if(infoMap.get('targetProperty') != undefined) {

			if(infoMap.get('targetProperty') == 'innerHTML' 
			   || infoMap.get('targetProperty') == 'innerText'){

				if(currNode.innerText != undefined 
				   && currNode.innerText.startsWith(infoMap.get('targetPropertyValue'))) {
					finalSet.add(currNode);
				}
				
			}
			
		} else if(infoMap.get('targetAttribute') != undefined) {
		
			if(currNode.attributes != undefined) {
				if(currNode.hasAttribute(infoMap.get('targetAttribute'))) {
					 //  if(currNode.getAttribute(infoMap.get('targetAttribute').contains(infoMap.get('targetAttribute')){
						// //return node;
						// finalList.push(currNode);
					 // }
	
					finalSet.add(currNode);
				}
			}

		}
	}

	return finalSet;
	
}


function getComponentByType(infoMap) {
	var nodesList = flattenDomNodes(infoMap.get('mainDiv').childNodes);

	var targetComponent;
	for(currNode of nodesList) {

		if(currNode.attributes != undefined) {
			if(currNode.hasAttribute(infoMap.get('targetAttribute'))) {
				if(currNode.innerText.startsWith(infoMap.get('targetAttributeValue'))){
					targetComponent = currNode;
					break;
				}
			}
		}

	}

	return targetComponent;
	
}

function getComponent(infoMap) {
	// var nodesList = flattenDomNodes(infoMap.get('mainDiv').childNodes);
	// var targetComponent;
	// for(currNode of nodesList) {

	// 	if(currNode.attributes != undefined) {
	// 		if(currNode.hasAttribute(infoMap.get('targetAttribute'))) {
	// 			if(currNode.innerText.startsWith(infoMap.get('targetAttributeValue'))){
	// 				targetComponent = currNode;
	// 				break;
	// 			}
	// 		}
	// 	}

	// }

	var targetComponent = getComponentByType(infoMap);

	if(targetComponent == undefined || targetComponent.childNodes == undefined || targetComponent.childNodes.length == 0){
		return undefined;
	}

	var nodesList2 = flattenDomNodes(targetComponent.childNodes);
	for(currNode of nodesList2) {
		if(currNode.hasAttribute('isvalue')) {
			return currNode;
		}
	}
}

function componentValue(infoMap) {

	var nodesList = flattenDomNodes(infoMap.get('mainDiv').childNodes);
	var targetComponent;
	for(currNode of nodesList) {

		if(currNode.attributes != undefined) {
			if(currNode.hasAttribute(infoMap.get('targetAttribute'))) {
				if(currNode.innerText.includes(infoMap.get('targetAttributeValue'))){
					targetComponent = currNode;
					break;
				}
			}
		}

	}

	if(targetComponent == undefined) {
		return undefined;
	}

	var nodesList2 = flattenDomNodes(targetComponent.childNodes);
	for(currNode of nodesList2) {
		if(currNode.hasAttribute('isvalue')) {
			if(currNode.tagName == 'INPUT'){
				return currNode.value;
			}
		}
	}

	//console.log(nodesList);
}

function updateComponentValue(infoMap) {

	var nodesList = flattenDomNodes(infoMap.get('mainDiv').childNodes);
	var targetComponent;
	for(currNode of nodesList) {

		if(currNode.attributes != undefined) {
			if(currNode.hasAttribute(infoMap.get('targetAttribute'))) {
				if(currNode.innerText.startsWith(infoMap.get('targetAttributeValue'))){
					targetComponent = currNode;
					break;
				}
			}
		}

	}

	var nodesList2 = flattenDomNodes(targetComponent.childNodes);
	for(currNode of nodesList2) {
		if(currNode.hasAttribute('isvalue')) {

			if(currNode.tagName == 'INPUT'){
				currNode.value = infoMap.get("updatedValue");
				break;
			}
			
		}
	}
	
	
}

function panelItemsSpacing(mainDiv, verticalSpacing, horizontalSpacing) {

	var controlsOptionsPanel = document.getElementById(`controlsOptionsPanel`);
	controlsOptionsPanel.setAttribute('exp_currControl', `gridInfo.currControl`);
	controlsOptionsPanel.setAttribute('currControl', gridInfo.currControl);

	for(currNode of mainDiv.childNodes) {
		currNode.style.margin = `${verticalSpacing} ${horizontalSpacing}`;
	}

	// for(currNode of controlsOptionsPanel.childNodes) {
	// 	currNode.style.margin = `${10} ${0}`;
	// }

	var blankDiv = document.createElement("div");
	blankDiv.id = `blankDiv`;
	blankDiv.style.height = `126`;
	controlsOptionsPanel.append(blankDiv);
	
}




function fontFactor(currKey) {

	//console.log("fontFactorfn");
    if(currKey.codePointAt() > 64 && currKey.codePointAt() < 97) {
        return 1;
    } else {
        return 0.63;
    }

    // var arr = numArray(0,200,1);
    // var charArr = [];
    // for(item of arr){
    //     // var item2 = item + "";
    //     // console.log(item2.codePointAt());
    //     charArr.push(String.fromCodePoint(item));
    // }

    // console.log(charArr);

    // A 65-90
    // a 97 - 122
    // @ 32 - 64
    // console.log(`a`.codePointAt());
    // console.log(`z`.codePointAt());
}


function actualLengthByFontFactor(textContent, fontSize) {


	if(textContent.length < 1){
		return 0;
	}
	
    var textContentArr = Array.from(textContent);
    var t1Arr = [];
    var t2Arr = [];

    var t1FF = fontFactor("A");
    var t2FF = fontFactor("a");

    for(item of textContentArr) {
        if(item.codePointAt() > 64 && item.codePointAt() < 97) {
            t1Arr.push(item);
        } else {
            t2Arr.push(item);
        }
    }

	var lenExp = textContentArr.length * fontSize * 0.62;
    var lenCalc = (t1Arr.length * fontSize * t1FF) + (t2Arr.length * fontSize * t2FF); 

	var finalLen = (lenExp + lenCalc) / 2;
    return lenCalc;
}


function cssStyleCopy(srcDiv, destDiv) {

	var keys = Object.keys(srcDiv.style); 
	var keysArr = Array.from(keys);
	//keysArr = keysArr.sort((n1,n2) => n1 - n2);
	var ix = 0;
	for(currKey of keysArr) {  

		if(Number.isNaN(parseInt(currKey))){
			break;
			//continue;
		}

		var styleProp = srcDiv.style[currKey];

		if(srcDiv.style[styleProp] == undefined || srcDiv.style[styleProp] == ''){
			continue;
		}
		
		destDiv.style[styleProp] = srcDiv.style[styleProp];
		ix+=1;
		
	}

	return destDiv;

}


function attributesCopy(srcDiv, destDiv) {

	var keys = Object.keys(srcDiv.attributes); 
	var keysArr = Array.from(keys);
	var ix = 0;
	for(currKey of keysArr) {  

		if(srcDiv.attributes[currKey] == undefined || srcDiv.attributes[currKey] == ''){
			continue;
		}
		
		destDiv.attributes[currKey] = srcDiv.attributes[currKey];
		ix+=1;
		
	}

	return destDiv;

}



function duplicateNode(mainDiv) {
	var newDiv = document.createElement('div');
	newDiv = mainDiv;
	return newDiv;
}

function numFrom(textContent) {

	//
	var textContentArr = Array.from(textContent);
	var finalArr = [];
	var numSeqLen = 0;
	for(item of textContentArr) {
        if(item.codePointAt() > 47 && item.codePointAt() < 58) {

			if(numSeqLen == 0){
				numSeqLen += 1; 
			}
			
			finalArr.push(item);
		} else {

			if(numSeqLen > 0){
				break;
			}
			
		}
	}

	var finalNum = parseInt(finalArr.join(""));
	if(finalNum == undefined) {
		throw new Error("invalid : has no number");
	}

	return finalNum;
}



function collectNumsFrom(textContent) {

	//
	var textContentArr = Array.from(textContent);
	var finalArr = [];
	var numSeqLen = 0;
	for(item of textContentArr) {
        if(item.codePointAt() > 47 && item.codePointAt() < 58) {

			if(numSeqLen == 0){
				numSeqLen += 1; 
			}
			
			finalArr.push(item);
		} else {

			// if(numSeqLen > 0){
			// 	break;
			// }
			
		}
	}

	var finalNum = parseInt(finalArr.join(""));
	if(finalNum == undefined) {
		throw new Error("invalid : has no number");
	}

	return finalNum;
}


function removeBlanks(str){
	var strArr = Array.from(str); 
	var finalArr = []; 
	for(c of strArr){
		if(c.codePointAt() != 32){
			finalArr.push(c);
		}
	}

	var res = finalArr.join('');
	return res;
}


function resolveExp(exp) {

	exp = removeBlanks(exp);
	var expParts = [];
	if(exp.includes('==')) {
		expParts = exp.trim().split("==");

		var lhs = expParts[0];
		var rhs = expParts[1];
	
		var lhsParts = [];
		var lhsRes;
		if(lhs.includes('.')){
			lhsParts = lhs.split(".");
		}

		lhsRes = globalThis[lhsParts[0]][lhsParts[1]];


		var rhsParts = [];
		var rhsRes;
		if(rhs.includes('?')){
			rhsParts = rhs.split("?");
			rhsRes = rhsParts[0];

			var rhsParts2 = [];
			if(rhsParts[1].includes(':')){
				rhsParts2 = rhsParts[1].split(':');
			}

			if(lhsRes == rhsRes) {
				return rhsParts2[0];
			} else {
				return rhsParts2[1];
			}

		}

		
	} else if(exp.includes('?')) {
	
		var expParts = exp.split('?');
		var lhs = expParts[0];
		var rhs = expParts[1];

		var lhsParts = [];
		var lhsRes;
		if(lhs.includes('.')){
			lhsParts = lhs.split(".");
		}

		lhsRes = globalThis[lhsParts[0]][lhsParts[1]];

		var rhsParts = [];
		if(rhs.includes(':')){
			rhsParts = rhs.split(':');
		}

		if(lhsRes) {
			return rhsParts[0];
		} else {
			return rhsParts[1];
		}

	
	} else if(exp.includes('.')) {
		expParts = exp.split(".");
		return globalThis[expParts[0]][expParts[1]];
	} else {
		return undefined; 
	}

	
}

function updateElementGroup(infoMap) {

	var containerDiv = infoMap.get('targetDiv');
	var styleAttributes = infoMap.get('styleAttributes');
	var elementAttributes = infoMap.get('elementAttributes');
	
	var nodesList = [];
	nodesList.push(containerDiv);

	if(infoMap.get('updateChildNodes')) {
		if(containerDiv.childNodes == undefined || containerDiv.childNodes.length == 0) {
			throw new Error('invalid element group');
		}
		var fList = flattenDomNodes(containerDiv.childNodes);
		fList.forEach(item => nodesList.push(item));
	}
		
	for(currNode of nodesList) {

		// if(currNode.id == `typingIndicator`){
		// 	var xn = 238;
		// }
		
		if(currNode.style != undefined) {

			if(styleAttributes != undefined){
				for(var i=0; i<styleAttributes.length; i++) {

					if(elementAttributes != undefined){

						if(currNode.getAttribute(elementAttributes[i]) != undefined) {
							var exp = currNode.getAttribute(elementAttributes[i]);
							var res = resolveExp(exp);
							if(res == undefined 
							   && (infoMap.get('validationInd') != undefined)
							   && (infoMap.get('validationInd'))
							  ){ 
								throw new Error(`failed to eval exp for ${currNode.id} ${exp}`);
							}
							currNode.style[styleAttributes[i]] = `${res}`; 
						}

					} else {
					
						if(currNode.getAttribute(styleAttributes[i]) != undefined) {
							var exp = currNode.getAttribute(styleAttributes[i]);
							var res = resolveExp(exp);
							currNode.style[styleAttributes[i]] = `${res}`; 
						}

					}

					
				}
			}
			
		}
	}
	
}



function addPropertyToChildNodes(infoMap) {

	var mainDiv = infoMap.get('mainDiv'); 
	var nodesList = flattenDomNodes(mainDiv.childNodes);

	if(infoMap.get('targetPropertyType') == `style`) {
		mainDiv.style[infoMap.get('targetProperty')] = infoMap.get('targetPropertyValue');
	} else {
		mainDiv.setAttribute(infoMap.get('targetProperty'), infoMap.get('targetPropertyValue'));
	}

	for(currNode of nodesList) {

		if(infoMap.get('targetPropertyType') == `style`) {
			if(currNode.style != undefined){
				currNode.style[infoMap.get('targetProperty')] = infoMap.get('targetPropertyValue');
			}
		} else {
			currNode.setAttribute(infoMap.get('targetProperty'), infoMap.get('targetPropertyValue'));
		}
		
	} 
	
}


function getExpAttributes(targetDiv){
	var finalArr = [];

	if(targetDiv == undefined){
		throw new Error(`error: param undefined`);
	}
	
	if(!targetDiv.hasAttributes()){
		throw new Error(`${targetDiv.id} has not attributes`);
	}

	for(item of targetDiv.getAttributeNames()){
		if(item.startsWith('exp')){
			finalArr.push(item);
		}
	}

	return finalArr;

}


function findAttVal(targetDiv) {

	var valArr = Object.values(targetDiv); 

	for(val of valArr){
		if(parseInt(val) < 30 && parseInt(val) > 20){
			console.log("3092");
		}
	}
}



function testRandomWithinLimits() {

	var ix = 0;
	var expResCount = 0;
	var expResCount_min = 0;
	var expResCount_max = 0;
	var invalidResCount = 0;
	var min = 10;
	var max = 100;
	var validNumSet = new Set();
	while(ix < 1000){
		var res = randomWithinLimits(min,max);

		if(res == min){
			expResCount_min+=1;
		} else if(res == max){
			expResCount_max+=1;
		} else if(res > max || res < min){
			invalidResCount+=1;
		} 

		validNumSet.add(res);
		ix+=1;
	}

	console.log("expResCount_min:", expResCount_min,
				"expResCount_max:", expResCount_max,
				"invalidResCount:", invalidResCount);

	console.log("validNumSet: ", validNumSet, "totalIter: ", ix);
	
}




function testSortedSet() {

	var sortedSet = new SortedSet();

	var numArr = numArray(1000,100,-1,1);
	//numArr = shuffle(numArr);
	console.log(numArr);
	
	for(var i=0; i<numArr.length; i++){
		sortedSet.add(numArr[i]);
	}

	console.log(sortedSet);

}












