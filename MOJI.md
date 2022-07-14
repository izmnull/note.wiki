"\u3042"; // => "あ"

/\u3042/.test('あ'); // => true

'あ'.charCodeAt(0); // => 12354

'あ'.charCodeAt(0).toString(16); // => "3042"

String.fromCharCode(12354); // => "あ"

String.fromCharCode(0x3042); // => "あ"