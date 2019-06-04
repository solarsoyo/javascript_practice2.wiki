関数を１つ変更、1つ付け加え
  //テーブル：tbodyタグ（id:tbl）の子要素に新しいタスクを追加する関数
  function addTask(newTask) {
    const tbody = document.getElementById('tbl');
    const row = tbody.insertRow(key);
    const cell1 = row.insertCell(0);
    const cell2 = row.insertCell(1);
    const cell3 = row.insertCell(2);
    const cell4 = row.insertCell(3);
    cell1.setAttribute('name','ID');
    cell1.textContent = key;
    cell2.textContent = newTask;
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
    key++;
    //入力した追加フォームを空にする
    document.getElementById('new-task').value = "";
    changeStatus();    
    deletion(tbody);
  }


  //削除ボタンをクリックすると、その行を非表示にする関数
  function deletion(tbody) {
    const deletionClick = document.getElementsByName('deletion-click');
    for (let i = 0; i < deletionClick.length; i++) {
      deletionClick[i].onclick = ()=> {
        const row = document.getElementsByTagName('tr')[i+1];
        tbody.removeChild(row);
        renumbering();
      };
    }
  }

  //削除したIDを振り直すための関数
  function renumbering() {
    const rows = document.getElementsByName('ID');
    for (let i = 0; i < rows.length; i++) {
      rows[i].textContent = i;
    }
    //削除したID分のkey値を減らす
    key--;
  }