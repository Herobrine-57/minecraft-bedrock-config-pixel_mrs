<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Juego de Disparos 3D</title>
  <style>
    body, html { margin: 0; overflow: hidden; height: 100%; background: #000; }
    canvas { display: block; }
    #info { position: absolute; color: white; top: 10px; left: 10px; font-family: sans-serif; z-index: 10; }
  </style>
</head>
<body>
<div id="info">Cargar juego...</div>
<script type="module">
  import * as THREE from 'https://cdn.skypack.dev/three@0.155.0';
  import { PointerLockControls } from 'https://cdn.skypack.dev/three/examples/jsm/controls/PointerLockControls.js';

  let scene, camera, renderer, controls, raycaster, bullets = [], npcs = [], maps = [], score = 0;

  init();
  animate();

  function init() {
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0x222222);

    camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);

    renderer = new THREE.WebGLRenderer();
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    controls = new PointerLockControls(camera, document.body);
    document.body.addEventListener('click', () => controls.lock());

    scene.add(controls.getObject());

    const light = new THREE.DirectionalLight(0xffffff, 1);
    light.position.set(10, 20, 10);
    scene.add(light);

    const floor = new THREE.Mesh(
      new THREE.PlaneGeometry(100, 100),
      new THREE.MeshStandardMaterial({ color: 0x333333 })
    );
    floor.rotation.x = -Math.PI / 2;
    scene.add(floor);

    raycaster = new THREE.Raycaster();

    spawnNPC();
    setupWeapons();

    document.addEventListener('mousedown', shoot);
    window.addEventListener('resize', onWindowResize);
  }

  function setupWeapons() {
    // Puedes cambiar propiedades para otras armas
    camera.userData.weapon = {
      damage: 25,
      speed: 2,
      color: 0xffff00
    };
  }

  function spawnNPC() {
    for (let i = 0; i < 5; i++) {
      const npc = new THREE.Mesh(
        new THREE.BoxGeometry(1, 2, 1),
        new THREE.MeshStandardMaterial({ color: 0xff0000 })
      );
      npc.position.set(Math.random()*40 - 20, 1, Math.random()*40 - 20);
      npc.userData.health = 100;
      scene.add(npc);
      npcs.push(npc);
    }
  }

  function shoot() {
    const bullet = new THREE.Mesh(
      new THREE.SphereGeometry(0.1, 8, 8),
      new THREE.MeshBasicMaterial({ color: camera.userData.weapon.color })
    );
    bullet.position.copy(camera.position);
    bullet.userData.velocity = new THREE.Vector3();
    camera.getWorldDirection(bullet.userData.velocity);
    bullet.userData.velocity.multiplyScalar(camera.userData.weapon.speed);
    scene.add(bullet);
    bullets.push(bullet);
  }

  function updateBullets() {
    for (let i = bullets.length - 1; i >= 0; i--) {
      const b = bullets[i];
      b.position.add(b.userData.velocity);
      if (b.position.length() > 100) {
        scene.remove(b);
        bullets.splice(i, 1);
        continue;
      }

      for (let j = npcs.length - 1; j >= 0; j--) {
        const npc = npcs[j];
        if (b.position.distanceTo(npc.position) < 1) {
          npc.userData.health -= camera.userData.weapon.damage;
          if (npc.userData.health <= 0) {
            scene.remove(npc);
            npcs.splice(j, 1);
            score++;
            document.getElementById('info').textContent = `Puntuación: ${score}`;
          }
          scene.remove(b);
          bullets.splice(i, 1);
          break;
        }
      }
    }
  }

  function animate() {
    requestAnimationFrame(animate);
    updateBullets();
    renderer.render(scene, camera);
  }

  function onWindowResize() {
    camera.aspect = window.innerWidth/window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  }
</script>
</body>
</html>
