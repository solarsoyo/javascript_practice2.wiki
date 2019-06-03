空欄のまま追加ボタンを押された時はエラーメッセージを表示させる
 
  //追加ボタンをクリックすると、テーブルにタスクを追加する関数を呼び出す
  const addButton = document.getElementById('add-button');
  addButton.addEventListener('click', ()=> {
    const newTask = document.getElementById('new-task').value;
    //タスクが入力されていない場合は入力欄にエラーを表示。そのまま連打されても登録されていないよう、エラーメッセージも登録できないようにする
    if (newTask !== "" && newTask !== "タスクを入力して下さい") {
      addTask(newTask);
    } else {
      document.getElementById('new-task').value = "タスクを入力して下さい";
    }
  });
  
  //テーブル：tbodyタグ（id:tbl）の子要素に新しいタスクを追加する関数
  function addTask(newTask) {
    const tbody = document.getElementById('tbl');
    const row = tbody.insertRow(key);
    const cell1 = row.insertCell(0);
    const cell2 = row.insertCell(1);
    const cell3 = row.insertCell(2);
    const cell4 = row.insertCell(3);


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
