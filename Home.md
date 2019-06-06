index.html-inputタグをbuttonタグに変更：23行目以降

    <!-- 新規タスクの入力欄 -->
    <h2>新規タスクの追加</h2>
    <input type="text" id="new-task" >
    <button id="add-button">追加</button>

# main.js-inputタグをbuttonタグに変更：38行目以降,55行目以降

  // 状態ボタン（最初は作業中ボタン）を作成する関数
  function addStatusButton(cell) {
    const statusButton = document.createElement('button');
    statusButton.textContent = "作業中";
    statusButton.setAttribute('name','status-click');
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

  // 削除ボタンを作成する関数
  function addDeletionButton(cell,tbody) {
    const deletionButton = document.createElement('button');
    deletionButton.textContent = "削除";
    cell.appendChild(deletionButton);
    // 削除ボタンをクリックしたときのイベント：親要素の親要素のtrタグを削除する
    deletionButton.addEventListener('click', ()=> {
      tbody.removeChild(deletionButton.parentNode.parentNode);
      renumbering();
    });
  }

# main.js -buttonタグに変更したことにより、valueの取得からtextContentの取得に変更：93行目以降

      //「作業中」をチェックしているときは状態が「完了」のタスクを非表示にする
    } else if(doingCheck.checked == true) {
      for (let i = 0; i < key; i++) {
        const row = document.getElementsByTagName('tr')[i+1];
        row.classList.remove('status-hidden');
        const status = document.getElementsByName('status-click')[i].textContent;
        if (status === "完了") {
          row.classList.add('status-hidden'); 
        } 
      } 
      //「完了」をチェックしているときは状態が「作業中」のタスクを非表示にする
    } else {
      for (let i = 0; i < key; i++) {
        const row = document.getElementsByTagName('tr')[i+1];
        row.classList.remove('status-hidden');
        const status = document.getElementsByName('status-click')[i].textContent;
        if (status === "作業中") {
          row.classList.add('status-hidden'); 
        } 
      } 
    }