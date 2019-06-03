 js:23-24行目を下記のとおり変更する

    const cell3Input = document.createElement('input');
    cell3Input.setAttribute('type','button');
    cell3Input.setAttribute('name','status-click');
    cell3Input.setAttribute('value',"作業中");
    cell3.appendChild(cell3Input);
    const cell4Input = document.createElement('input');
    cell4Input.setAttribute('type','button');
    cell4Input.setAttribute('name','deletion-click');
    cell4Input.setAttribute('value',"削除");
    cell4.appendChild(cell4Input); 
