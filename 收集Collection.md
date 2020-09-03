```java
(function(window){
                function drawPrintBackImg(erpText) {
                    var width = document.body.clientWidth;
                    var height = document.body.clientHeight;
                    var printWidth = 20;
                    var printHeight = 30;
                    function drawPrintLine(printWidth, printHeight) {
                        for (var w = 0; printWidth < width; w++) {
                            var div = document.createElement("div");
                            div.id = "mask_div_" + h + "_" + w;
                            div.innerText = erpText;
                            div.style.left = printWidth + "px";
                            div.style.top = printHeight + "px";
                            div.style.opacity = "0.1 !important";
                            div.style.display = "block";
                            div.style.height = "80px";
                            div.style.width = "100px";
                            div.style.textAlign = "center";
                            div.style.color = "#FF0000";
                            div.style.fontSize = "14px";
                            div.style.pointerEvents = "none";
                            div.style.zIndex = 9999;
                            div.style.overflow = "hidden";
                            div.style.position = "fixed";
                            div.style.transform = "rotate(-25deg)";
                            div.style.opacity = "0.1";
                            document.body.appendChild(div);
                            printWidth += 200;
                        }
                    }
                    for (var h = 0; printHeight < height; h++) {
                        drawPrintLine(printWidth, printHeight);
                        printHeight += 100;
                    }
                }
                window.$drawWaterMark={
                    drawPrintBackImg:drawPrintBackImg,
                    userPin : "$!{userPin}"
                }
            })(window)
```
GIT代码行数统计  
```
git log --format='%aN' --after="2020-08-01 00:00:00" --before="2020-09-01 00:00:00" | sort -u | while read name; do echo -en "$name\t";  git log   --after="2020-08-01 00:00:00" --before="2020-09-01 00:00:00" --author="$name" --pretty=tformat: --numstat | awk '{ add += $1; subs += $2; loc += $1 + $2 } END { printf "added lines: %s, removed lines: %s, total lines: %s\n", add, subs, loc }' -; done
```

