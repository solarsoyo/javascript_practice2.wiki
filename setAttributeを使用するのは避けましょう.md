  //テーブル：tbodyタグ（id:tbl）の子要素に新しいタスクを追加する関数
  function addTask(newTask) {
    const tbody = document.getElementById('tbl');
    const row = tbody.insertRow(key);
    const cell1 = row.insertCell(0);
    const cell2 = row.insertCell(1);
    const cell3 = row.insertCell(2);
    const cell4 = row.insertCell(3);
    cell1.name = "ID";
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
    const statusButton = document.createElement('button');
    statusButton.textContent = "作業中";
    statusButton.name = "status-click";
    cell.appendChild(statusButton);
    // 状態ボタンをクリックしたときのイベント:作業中は完了に、完了は作業中に
    statusButton.addEventListener('click', ()=> {
      if (statusButton.textContent === "作業中") {
        statusButton.textContent = "完了";
      } else {
        statusButton.textContent = "作業中";
      }
    });
  }