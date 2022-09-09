# PKLSkuy Apps - Cari Jasa Tukang Anda Disini Secara Online.

## Introduction
PKLSkuy Apps dibuat dengan menggunakan ReactJS pada front-end serta menggunakan Framework expressJS pada back-end. PKLSkuy merupakan aplikasi berbasis website yang menyediakan jasa mencari tukang bangunan.
Infrastruktur Aplikasi
![mern-stack](https://webimages.mongodb.com/_com_assets/cms/mern-stack-b9q1kbudz0.png?auto=format%2Ccompress)
Infrastruktur aplikasi menggunakan susunan teknologi MERN Stack, yang memudahkan dalam membangun aplikasi secara universal menggunakan Mongo, Express, React, dan NodeJS.


## Getting Started
### Instalasi Dependencies
- Install Git

  - [Git for Windows](https://git-scm.com/download/win)

- Install npm

  - Untuk instalasi Node.js dan NPM pada Windows, dapat diunduh pada situs berikut:
    - https://nodejs.org/en/#home-downloadhead
  - Gunakan Node.js versi 16.17.0, yang merupakan versi Long Term Support (LTS) saat ini.

### Menjalankan Aplikasi
```
git clone https://github.com/haerulysin/PKLSkuy.git 
cd PKLSkuy
npm install
cd server && npm install
cd ../client && npm install
cd ../
npm run dev
```

### Perintah yang tersedia
`npm run backend `- menjalankan RESTful API PKLSkuy. <br />
`npm run frontend` - menjalankan Front-end. <br />
`npm run dev` - menjalankan aplikasi secara keseluruhan (front-end dan back-end). <br />


## Struktur Folder & File
```
.PKLSkuy
├── client
|   ├── build
|   ├── public
|   |   └── upload
|   └── src
|       ├── App.js
|       ├── assets
|       |   ├── img
|       |   └── jss
|       ├── components
|       |   ├── Theme
|       |   └── MainLayout
|       ├── index.js
|       ├── redux
|       ├── routes.js
|       └── views
|           ├── CarikerjaPage
|           ├── Home
|           ├── LoginPage
|           ├── LogoutPage
|           ├── MyProyekPage
|           ├── PesanPage
|           ├── PostingProyekPage
|           ├── ProfilePage
|           ├── ProyekPage
|           ├── RegisterPage
|           └── UserPage
└── server
    ├── config
    |   ├── globalkeys.js
    |   └── passport.js
    ├── models
    |   ├── conversations.model.js
    |   ├── message.model.js
    |   ├── project.model.js
    |   ├── proposal.model.js
    |   ├── review.model.js
    |   └── user.model.js
    ├── routes
    |   ├── chat.route.js
    |   ├── project.route.js
    |   ├── proposal.route.js
    |   ├── review.route.js
    |   ├── upload.route.js
    |   └── user.route.js
    ├── server.js
    └── validation
        ├── login.validation.js
        └── register.validation.js
```
Secara garis besar struktur folder pada direktori utama dibedakan menjadi 2 bagian yaitu client yang berisi program front-end menggunakan ReactJS, dan server yang berisi program RESTful API.

### ReactJS (front-end)
Pada folder bagian front-end program terdapat pada folder client yang dimana folder utama dari ReactJS terdapat pada client/src. Untuk file utama pada ReactJS terdapat pada file index.js dan App.js yang berisi komponen root dari ReactJS. Pada folder tersebut terdapat beberapa bagian diantaranya komponen yang reusable terdapat pada direktori components, direktori assets terdiri dari file jss dan gambar pada program. Untuk mapping URL terdapat pada file routes.js
### RESTful API (Back-end)
RESTful API menggunakan kerangka kerja web expess. Aplikasi utama berada pada file server.js. Untuk konfigurasi terdapat pada folder config file globalkeys.js yang dimana file tersebut berisi URL dari autentikasi MongoDB dan secret key dari JWT.


# RESTful API (ExpressJS)
## Login User
Melakukan autentikasi pengguna mengguunakan email dan password.

### URL
`POST /login`
	
### Request Form Data
| Parameter |   Type  |  Requirement Type |
| --- | --- | --- |
| email | string |  Required |
| password | string |  Required |

### _Contoh Penggunaan_
```
var urlencoded = new URLSearchParams();
urlencoded.append("email", "test@me.com");
urlencoded.append("password", "12345678");

var requestOptions = {
  method: 'POST',
  headers: myHeaders,
  body: urlencoded,
  redirect: 'follow'
};

fetch("http://localhost:5100/api/users/login", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```


### Respon
| Parameter |   Type  |
| --- | --- |
| success| Boolean|
| token| string |


## Cek Email Terdaftar
Melakukan pengecekan apakah email sudah terdaftar atau belum.

### URL
`POST /checkAvailableEmail`
	
### Request Form Data
| Parameter |   Type  |  Requirement Type |
| --- | --- | --- |
| email | string |  Required |

### _Contoh Penggunaan_
```
var urlencoded = new URLSearchParams();

var requestOptions = {
  method: 'POST',
  headers: myHeaders,
  body: urlencoded,
  redirect: 'follow'
};

fetch("http://localhost:5100/api/users/checkAvailableEmail", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```


### Respon
| Parameter |   Type  |
| --- | --- |
| status| Integer|
| success| string |

## Register
Melakukan registrasi pengguna baru.

### URL
`POST /register`
	
### Request Form Data
| Parameter |   Type  |  Requirement Type |
| --- | --- | --- |
| fullName | string |  Required |
| regemail | array |  Required |
| password | array |  Required |
| password2 | array |  Required |
| email | string |  Required |
| username | string |  Required |
| reputation | string |  Optional |
| biodata | string |  Optional |

### _Contoh Penggunaan_
```
var urlencoded = new URLSearchParams();
urlencoded.append("fullName", "sadsadsda");
urlencoded.append("password", "12345678");
urlencoded.append("password2", "12345678");
urlencoded.append("username", "abcdefss");
urlencoded.append("email", "test@a.com");

var requestOptions = {
  method: 'POST',
  headers: myHeaders,
  body: urlencoded,
  redirect: 'follow'
};

fetch("http://localhost:5100/api/users/register", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```


### Respon
| Parameter |   Type  |
| --- | --- |
| _id| ObjectID|
| fullName| string |
| email| string |
| auth [username] | string |
| auth [password] | string |
| verification[identityVerification] | boolean |
| verification[phonenumberVerification] | boolean |
| verification[emailVerification] | boolean |
| address | string |
| reputation | integer |
| biodata | string |
| joinedOn | Date |


## Ganti Password
Melakukan pergantian password pengguna.

### Authentication
Requires JWT Cookie.


### URL
`PATCH /changePassword`
	
### Request Form Data
| Parameter |   Type  |  Requirement Type |
| --- | --- | --- |
| id | ObjectID | |  Required |
| currentpassword | string |  Required |
| password2 | string |  Required |


### _Contoh Penggunaan_
```
var myHeaders = new Headers();
myHeaders.append("User-Agent", "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/104.0.0.0 Safari/537.36");
myHeaders.append("Content-Type", "application/x-www-form-urlencoded");
myHeaders.append("Cookie", "token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjYzMTdkYTdhOTQxOTYwNmJhYzc5MGE0YyIsImZ1bGxOYW1lIjoiQXdzZHNhYSIsInBob3RvUHJvZmlsZSI6IiIsImlhdCI6MTY2MjY4ODg1MSwiZXhwIjoxNjYyNzc1MjUxfQ.T51_4kS2Xd1aGEI_dfdBVXnXO5ZTJMRPyv1Cb2__3hI");

var urlencoded = new URLSearchParams();
urlencoded.append("currentpassword", "12345678");
urlencoded.append("password2", "123456781");
urlencoded.append("id", "631aa0f9d1fc85692004baef");

var requestOptions = {
  method: 'PATCH',
  headers: myHeaders,
  body: urlencoded,
  redirect: 'follow'
};

fetch("http://localhost:5100/api/users/changePassword", requestOptions)
  .then(response => response.text())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```


### Respon
| Parameter |   Type  |
| --- | --- |
| status | Integer |
| message| string |

## License
[ISC License](https://www.isc.org/) - see the [LICENSE](https://github.com/haerulysin/BACKEND-PKLSKUY/blob/master/LICENSE) file.