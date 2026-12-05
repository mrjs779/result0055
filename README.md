# result0055
function doGet() {
  return HtmlService.createHtmlOutputFromFile('Index')
      .setTitle('School Result Portal')
      .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}

function getResult(rollNo) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Results");
  var data = sheet.getDataRange().getValues();
  
  for (var i = 1; i < data.length; i++) {
    if (data[i][0].toString().trim() === rollNo.toString().trim()) {
      return {
        found: true,
        rollNo: data[i][0],
        name: data[i][1],
        className: data[i][2],
        hindi: data[i][3],
        english: data[i][4],
        maths: data[i][5],
        science: data[i][6],
        total: data[i][7],
        percentage: Number(data[i][8]).toFixed(2),
        status: data[i][9]
      };
    }
  }
  return { found: false };
}
