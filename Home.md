index.html-inputタグをbuttonタグに変更：23行目以降

    <!-- 新規タスクの入力欄 -->
    <h2>新規タスクの追加</h2>
    <input type="text" id="new-task" >
    <button id="add-button">追加</button>

main.js-inputタグをbuttonタグに変更：38行目以降,55行目以降

  // 状態ボタン（最初は作業中ボタン）を作成する関数
  function addStatusButton(cell) {
    const statusButton = document.createElement('button');

  // 削除ボタンを作成する関数
  function addDeletionButton(cell,tbody) {
    const deletionButton = document.createElement('button');