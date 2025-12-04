<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>S Q SS</title>
<style>
body{font-family:Arial;background:#f0f0f0;margin:0;padding:0;}
.box{width:500px;margin:20px auto;background:white;padding:20px;border-radius:8px;box-shadow:0 0 10px rgba(0,0,0,0.1);}
input,textarea,select{width:100%;padding:8px;margin-top:8px;border:1px solid #ccc;border-radius:6px;}
button{padding:8px 12px;background:#0066ff;color:white;border:none;border-radius:6px;cursor:pointer;margin-top:10px;}
h2{text-align:center;}
.logout-btn{float:right;background:#ff3333;}
.post{background:#fafafa;border:1px solid #ddd;padding:10px;border-radius:6px;margin-top:10px;}
.verified-badge{display:inline-block;width:16px;height:16px;background:#1877F2;color:white;font-size:12px;font-weight:bold;border-radius:50%;text-align:center;line-height:16px;margin-left:5px;}
.friend-item{display:flex;justify-content:space-between;align-items:center;margin-bottom:5px;}
.chat-box{border:1px solid #ccc;height:250px;overflow-y:auto;padding:10px;margin-top:10px;background:#f9f9f9;border-radius:6px;}
.chat-message{margin:5px 0;padding:5px 10px;border-radius:6px;max-width:70%;}
.sent{background:#0066ff;color:white;margin-left:auto;}
.received{background:#ccc;margin-right:auto;}
</style>
</head>
<body>

<!-- LOGIN -->
<div id="loginBox" class="box" style="display:none;">
<h2>S Q SS</h2>
<input id="loginUser" placeholder="Email or Username">
<input id="loginPass" type="password" placeholder="Password">
<button onclick="login()">Login</button>
<p style="text-align:center;margin-top:10px;">No account? <a href="#" onclick="showSignup()">Signup</a></p>
</div>

<!-- SIGNUP -->
<div id="signupBox" class="box" style="display:none;">
<h2>S Q SS</h2>
<input id="signName" placeholder="Name">
<input id="signUsername" placeholder="Username">
<input id="signEmail" placeholder="Email">
<input id="signPass" type="password" placeholder="Password">
<button onclick="signup()">Create Account</button>
<p style="text-align:center;margin-top:10px;">Already have account? <a href="#" onclick="showLogin()">Login</a></p>
</div>

<!-- SOCIAL FEED -->
<div id="socialBox" class="box" style="display:none;">
<button class="logout-btn" onclick="logout()">Logout</button>
<h2>S Q SS</h2>
<textarea id="postText" placeholder="Write something..."></textarea>
<button onclick="createPost()">Post</button>
<h3>All Posts</h3>
<div id="postList"></div>

<h3>Friends</h3>
<div id="friendList"></div>

<h3>Search Users</h3>
<input id="searchUser" placeholder="Search Username">
<button onclick="searchUser()">Search</button>
<div id="searchResult"></div>

<h3>Chat</h3>
<div id="chatFriendName"></div>
<div class="chat-box" id="chatBox"></div>
<input id="chatInput" placeholder="Type message">
<button onclick="sendMessage()">Send</button>
</div>

<!-- ADMIN PANEL -->
<div id="adminBox" class="box" style="display:none;">
<button class="logout-btn" onclick="logout()">Logout</button>
<h2>S Q SS - Admin Panel</h2>
<h3>User List</h3>
<div id="adminUserList"></div>
<h3>Posts</h3>
<div id="adminPosts"></div>
</div>

<script>
// DATA
let users = JSON.parse(localStorage.getItem("users")) || [];
let posts = JSON.parse(localStorage.getItem("posts")) || [];
let chats = JSON.parse(localStorage.getItem("chats")) || [];
let currentUser = JSON.parse(localStorage.getItem("currentUser")) || null;
const ADMIN_USER = "1122", ADMIN_PASS = "1122";

// UTILS
function saveData(){localStorage.setItem("users",JSON.stringify(users));localStorage.setItem("posts",JSON.stringify(posts));localStorage.setItem("chats",JSON.stringify(chats));}

// DISPLAY LOGIN / SIGNUP / SOCIAL / ADMIN
function checkLogin(){
    if(!currentUser){document.getElementById("loginBox").style.display="block";}
    else if(currentUser.username===ADMIN_USER){document.getElementById("adminBox").style.display="block";loadAdmin();}
    else{document.getElementById("socialBox").style.display="block";renderPosts();renderFriends();}
}

// SHOW FORMS
function showSignup(){document.getElementById("loginBox").style.display="none";document.getElementById("signupBox").style.display="block";}
function showLogin(){document.getElementById("signupBox").style.display="none";document.getElementById("loginBox").style.display="block";}

// SIGNUP
function signup(){
let n=document.getElementById("signName").value;
let u=document.getElementById("signUsername").value;
let e=document.getElementById("signEmail").value;
let p=document.getElementById("signPass").value;
if(!n||!u||!e||!p)return alert("Fill all fields");
if(u===ADMIN_USER)return alert("Username reserved");
if(users.find(x=>x.username===u))return alert("Username taken");
let id=Date.now();
users.push({id,name:n,username:u,email:e,pass:p,verified:false,friends:[],pendingRequests:[]});
saveData();alert("Signup success");showLogin();
}

// LOGIN
function login(){
let u=document.getElementById("loginUser").value;
let p=document.getElementById("loginPass").value;
if(u===ADMIN_USER&&p===ADMIN_PASS){currentUser={username:ADMIN_USER};localStorage.setItem("currentUser",JSON.stringify(currentUser));location.reload();return;}
let found=users.find(x=>(x.username===u||x.email===u)&&x.pass===p);
if(!found)return alert("Wrong credentials");
currentUser=found;localStorage.setItem("currentUser",JSON.stringify(currentUser));location.reload();
}

// LOGOUT
function logout(){currentUser=null;localStorage.removeItem("currentUser");location.reload();}

// POSTS
function createPost(){
let t=document.getElementById("postText").value;if(!t.trim())return;
posts.unshift({id:Date.now(),author:currentUser.username,text:t});saveData();document.getElementById("postText").value="";renderPosts();
}
function renderPosts(){
let pl=document.getElementById("postList");pl.innerHTML="";
posts.forEach(p=>{
let u=users.find(x=>x.username===p.author);
let badge=(u&&u.verified)?'<span class="verified-badge">✔</span>':'';
pl.innerHTML+=`<div class="post"><b>${p.author}</b>${badge}<br>${p.text}</div>`;
});
}

// FRIENDS
function renderFriends(){
let fl=document.getElementById("friendList");fl.innerHTML="";
currentUser.friends.forEach(fid=>{
let f=users.find(x=>x.id===fid);
if(f)fl.innerHTML+=`<div class="friend-item">${f.username} <button onclick="openChat(${fid})">Chat</button></div>`;
});
}

// SEARCH USER
function searchUser(){
let q=document.getElementById("searchUser").value.trim();
let res=document.getElementById("searchResult");res.innerHTML="";
if(!q)return;
let u=users.find(x=>x.username===q);
if(!u){res.innerHTML="No user found";return;}
let alreadyFriend=currentUser.friends.includes(u.id);
let btnText=alreadyFriend?"Friend":"Add Friend";
res.innerHTML=`${u.username} (${u.name}) <button onclick="sendFriendRequest(${u.id})">${btnText}</button>`;
}

// FRIEND REQUEST
function sendFriendRequest(targetId){
let target=users.find(x=>x.id===targetId);
if(!target)return alert("User not found");
if(target.pendingRequests.includes(currentUser.id))return alert("Request already sent");
target.pendingRequests.push(currentUser.id);saveData();alert("Friend Request Sent");
}

// CHAT
let activeChatId=null;
function openChat(fid){
activeChatId=fid;
let f=users.find(x=>x.id===fid);
document.getElementById("chatFriendName").innerText="Chat with "+f.username;
renderChat();
}
function sendMessage(){
if(activeChatId===null)return;
let txt=document.getElementById("chatInput").value.trim();
if(!txt)return;
let chat=chats.find(c=>c.between.includes(currentUser.id)&&c.between.includes(activeChatId));
if(!chat){chat={between:[currentUser.id,activeChatId],messages:[]};chats.push(chat);}
chat.messages.push({sender:currentUser.id,text:txt,time:Date.now()});saveData();document.getElementById("chatInput").value="";renderChat();
}
function renderChat(){
let cb=document.getElementById("chatBox");cb.innerHTML="";
let chat=chats.find(c=>c.between.includes(currentUser.id)&&c.between.includes(activeChatId));
if(!chat)return;
chat.messages.forEach(m=>{
let cls=m.sender===currentUser.id?"chat-message sent":"chat-message received";
let u=users.find(x=>x.id===m.sender);
cb.innerHTML+=`<div class="${cls}"><b>${u.username}:</b> ${m.text}</div>`;
cb.scrollTop=cb.scrollHeight;
});
}

// ADMIN PANEL
function loadAdmin(){
let ul=document.getElementById("adminUserList");ul.innerHTML="";
users.forEach((u,i)=>{
let badge=u.verified?'<span class="verified-badge">✔</span>':'';
ul.innerHTML+=`<div><b>${u.username}</b>${badge} (${u.name})
<button onclick="verifyUser(${i})">Verify</button>
<button onclick="unverifyUser(${i})">Unverify</button></div>`;
});
let pl=document.getElementById("adminPosts");pl.innerHTML="";
posts.forEach(p=>{pl.innerHTML+=`<div class="post">${p.author}: ${p.text}</div>`;});
}
function verifyUser(i){users[i].verified=true;saveData();loadAdmin();}
function unverifyUser(i){users[i].verified=false;saveData();loadAdmin();}

checkLogin();
</script>
</body>
</html>
