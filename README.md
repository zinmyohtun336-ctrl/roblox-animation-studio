

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Roblox Animation Studio</title>

<style>
body {
  margin: 0;
  overflow: hidden;
  background: #91c9f4;
  font-family: Arial;
}
canvas {
  display: block;
}
.controls {
  position: fixed;
  bottom: 20px;
  width: 100%;
  display: flex;
  justify-content: center;
  gap: 8px;
}
button {
  padding: 12px 16px;
  border: 0;
  border-radius: 10px;
  background: #174c91;
  color: white;
  font-weight: bold;
}
</style>
</head>

<body>

<div class="controls">
  <button onclick="animateBoy('idle')">Idle</button>
  <button onclick="animateBoy('walk')">Walk</button>
  <button onclick="animateBoy('run')">Run</button>
  <button onclick="animateBoy('jump')">Jump</button>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script>
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x91c9f4);

const camera = new THREE.PerspectiveCamera(
  45, window.innerWidth/window.innerHeight, 0.1, 100
);
camera.position.set(4, 4, 8);
camera.lookAt(0, 1.5, 0);

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff, 0x666666, 2));

const light = new THREE.DirectionalLight(0xffffff, 2);
light.position.set(5, 8, 5);
scene.add(light);

function createPart(w,h,d,color,x,y,z,parent) {
  const mesh = new THREE.Mesh(
    new THREE.BoxGeometry(w,h,d),
    new THREE.MeshStandardMaterial({color})
  );
  mesh.position.set(x,y,z);
  parent.add(mesh);
  return mesh;
}

// Ground
createPart(100,0.2,100,0x62a653,0,-0.1,0,scene);

// Character
const boy = new THREE.Group();
scene.add(boy);

const torso = new THREE.Group();
torso.position.y = 2;
boy.add(torso);

// Blue hoodie
createPart(1.1,1.2,0.6,0x1264d5,0,0,0,torso);

// Head
const head = createPart(
  0.9,0.9,0.9,0xf2b77f,0,1.05,0,torso
);

// Hair
createPart(0.95,0.25,0.95,0x38251e,0,1.52,0,torso);

// Eyes
createPart(0.1,0.13,0.04,0x111111,-0.2,1.08,0.46,torso);
createPart(0.1,0.13,0.04,0x111111,0.2,1.08,0.46,torso);

// Arms
const arms = [];
for (let side of [-1,1]) {
  const arm = new THREE.Group();
  arm.position.set(side*0.7,0.35,0);
  torso.add(arm);
  createPart(0.3,0.85,0.35,0x1264d5,0,-0.35,0,arm);
  arms.push(arm);
}

// Legs
const legs = [];
for (let side of [-1,1]) {
  const leg = new THREE.Group();
  leg.position.set(side*0.28,-0.65,0);
  boy.add(leg);
  createPart(0.4,0.9,0.45,0x20232a,0,-0.4,0,leg);
  createPart(0.45,0.2,0.65,0xffffff,0,-0.9,0.1,leg);
  legs.push(leg);
}

let motion = "idle";
let time = 0;

function animateBoy(type) {
  motion = type;
  time = 0;
}

function render() {
  requestAnimationFrame(render);
  time += 0.04;

  const speed = motion === "run" ? 12 :
                motion === "walk" ? 6 : 0;

  if (motion === "jump") {
    boy.position.y = Math.max(0,Math.sin(time*3)*1.5);
    arms.forEach(a => a.rotation.x = -0.8);
    if (time > 1.05) {
      boy.position.y = 0;
      animateBoy("idle");
    }
  } else {
    boy.position.y = speed ?
      Math.abs(Math.sin(time*speed))*0.08 : 0;

    legs.forEach((leg,i) => {
      leg.rotation.x = speed ?
        Math.sin(time*speed+i*Math.PI)*0.65 : 0;
    });

    arms.forEach((arm,i) => {
      arm.rotation.x = speed ?
        Math.sin(time*speed+i*Math.PI+Math.PI)*0.5 : 0;
    });
  }

  renderer.render(scene,camera);
}

render();

window.addEventListener("resize",()=>{
  camera.aspect = window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth,window.innerHeight);
});
</script>
</body>
</html> 
