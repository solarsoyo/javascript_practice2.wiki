下記のとおり修正した。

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
    addStatusButton(cell3);
    addDeletionButton(cell4,tbody);
    key++;
    //入力した追加フォームを空にする
    document.getElementById('new-task').value = "";
  }
  
  // 状態ボタン（最初は作業中ボタン）を作成する関数
  function addStatusButton(cell) {
    const statusButton = document.createElement('input');
    statusButton.setAttribute('type','button');
    statusButton.setAttribute('name','status-click');
    statusButton.setAttribute('value',"作業中");
    cell.appendChild(statusButton);
    // 状態ボタンをクリックしたときのイベント:作業中は完了に、完了は作業中に
    statusButton.addEventListener('click', ()=> {
      if (statusButton.value === "作業中") {
        statusButton.value = "完了";
      } else {
        statusButton.value = "作業中";
      }
    });
  }

  // 削除ボタンを作成する関数
  function addDeletionButton(cell,tbody) {
    const deletionButton = document.createElement('input');
    deletionButton.setAttribute('type','button');
    deletionButton.setAttribute('value',"削除");
    cell.appendChild(deletionButton);
    // 削除ボタンをクリックしたときのイベント：親要素の親要素のtrタグを削除する
    deletionButton.addEventListener('click', ()=> {
      tbody.removeChild(deletionButton.parentNode.parentNode);
      renumbering();
    });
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