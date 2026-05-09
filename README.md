let x = prompt('isim yaz');
let s = '';

if (x == 'gülsenem') {

    for (let i = 0; i < x.length; i++) {
        alert(x[i]);
    }

} else if (x == 'Hurlika') {

    for (let i = 0; i < x.length; i++) {
        s = s + x[i];
        alert(s);
    }

} else {
    alert('yanlış isim girildi');
}



let x = prompt('isim yaz');
let s = '';

if (x == 'gülsenem') {

    
    for (let i = x.length - 1; i >= 0; i--) {
        alert(x[i]);
    }

} else if (x == 'Hurlika') {

    
    for (let i = x.length - 1; i >= 0; i--) {
        s = s + x[i];
        alert(s);
    }

} else {
    alert('yanlış isim girildi');
}

let x = prompt('isim yaz');
let s = '';

if (x == 'Hurlika') {

    for (let i = x.length; i > 0; i--) {

        for (let j = 0; j < i; j++) {
            s += x[j];
        }

        s += '\n';
    }

    alert(s);

} else {
    alert('yanlış giriş');
}
