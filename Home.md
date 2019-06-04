



関数を１つ変更、1つ付け加え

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