<script setup lang="ts">
import { ref, computed } from "vue";

interface Member {
	name: string;
	id: number;
}

interface Team {
	members: Member[];
	color: string;
}

interface Ball {
	id: number;
	x: number;
	y: number;
	vx: number;
	vy: number;
	color: string;
	name: string;
	teamIndex: number;
	rotation: number;
	rotationSpeed: number;
}

interface Obstacle {
	x: number;
	y: number;
	type: "circle" | "bumper";
}

const memberInput = ref("");
const members = ref<Member[]>([]);
const membersPerTeam = ref(3);
const teams = ref<Team[]>([]);
const isSpinning = ref(false);
const balls = ref<Ball[]>([]);
const obstacles = ref<Obstacle[]>([]);
const showAnimation = ref(false);
let nextId = 0;

const colors = [
	"#FF6B6B",
	"#4ECDC4",
	"#45B7D1",
	"#FFA07A",
	"#98D8C8",
	"#F7DC6F",
	"#BB8FCE",
	"#85C1E2",
];

// 장애물 생성
const createObstacles = () => {
	const obs: Obstacle[] = [];

	// 핀볼 스타일 범퍼들 (더 많은 충돌을 위해)
	for (let row = 0; row < 6; row++) {
		for (let col = 0; col < 7; col++) {
			if ((row + col) % 2 === 0) {
				obs.push({
					x: col * 14 + 7,
					y: row * 15 + 10,
					type: Math.random() > 0.5 ? "bumper" : "circle",
				});
			}
		}
	}

	return obs;
};

const addMembers = () => {
	const input = memberInput.value.trim();
	if (!input) return;

	// 쉼표와 스페이스로 구분
	const names = input
		.split(/[,\s]+/)
		.map((name) => name.trim())
		.filter((name) => name.length > 0);

	names.forEach((name) => {
		members.value.push({ name, id: nextId++ });
	});

	memberInput.value = "";
};

const removeMember = (id: number) => {
	members.value = members.value.filter((m) => m.id !== id);
};

const shuffle = <T>(array: T[]): T[] => {
	const shuffled = [...array];
	for (let i = shuffled.length - 1; i > 0; i--) {
		const j = Math.floor(Math.random() * (i + 1));
		[shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
	}
	return shuffled;
};

const spinRoulette = async () => {
	if (members.value.length === 0) {
		alert("팀원을 추가해주세요!");
		return;
	}

	if (membersPerTeam.value < 1) {
		alert("팀당 인원은 1명 이상이어야 합니다!");
		return;
	}

	isSpinning.value = true;
	showAnimation.value = true;
	teams.value = [];
	balls.value = [];
	obstacles.value = createObstacles();

	// 팀 수 계산
	const numTeams = Math.ceil(members.value.length / membersPerTeam.value);

	// 팀 배정 미리 계산
	const shuffledMembers = shuffle(members.value);
	const teamAssignments: number[] = [];

	shuffledMembers.forEach((_, index) => {
		teamAssignments.push(Math.floor(index / membersPerTeam.value));
	});

	// 공 생성 (화면 위쪽에서 시작, 시간차를 두고 떨어뜨림)
	shuffledMembers.forEach((member, index) => {
		setTimeout(() => {
			balls.value.push({
				id: member.id,
				x: Math.random() * 60 + 20, // 20-80% 사이 (중앙에 더 집중)
				y: -10,
				vx: (Math.random() - 0.5) * 8, // 더 강한 초기 속도
				vy: Math.random() * 3 + 4,
				color: colors[teamAssignments[index] % colors.length],
				name: member.name,
				teamIndex: teamAssignments[index],
				rotation: 0,
				rotationSpeed: (Math.random() - 0.5) * 10,
			});
		}, index * 200); // 200ms 간격으로 떨어뜨림
	});

	// 물리 시뮬레이션
	const animationDuration = 6000; // 6초로 증가
	const startTime = Date.now();
	const gravity = 0.25; // 더 강한 중력
	const friction = 0.985; // 약간 더 마찰
	const bounce = 0.8; // 더 탄력적인 바운스
	const bumperBoost = 2.5; // 범퍼 충돌 시 가속도

	const animate = () => {
		const elapsed = Date.now() - startTime;

		if (elapsed > animationDuration) {
			// 애니메이션 종료, 팀 결과 표시
			const newTeams: Team[] = [];

			for (let i = 0; i < numTeams; i++) {
				newTeams.push({
					members: [],
					color: colors[i % colors.length],
				});
			}

			shuffledMembers.forEach((member, index) => {
				const teamIndex = teamAssignments[index];
				newTeams[teamIndex].members.push(member);
			});

			teams.value = newTeams;
			isSpinning.value = false;

			setTimeout(() => {
				showAnimation.value = false;
				balls.value = [];
			}, 500);

			return;
		}

		// 각 공 업데이트
		balls.value.forEach((ball) => {
			// 중력 적용
			ball.vy += gravity;

			// 속도 업데이트
			ball.x += ball.vx;
			ball.y += ball.vy;

			// 회전 업데이트
			ball.rotation += ball.rotationSpeed;

			// 마찰
			ball.vx *= friction;
			ball.vy *= friction;

			// 벽 충돌 (더 강한 반발)
			if (ball.x <= 3 || ball.x >= 97) {
				ball.vx *= -bounce;
				ball.x = ball.x <= 3 ? 3 : 97;
				ball.rotationSpeed *= -1;
			}

			// 바닥 충돌
			if (ball.y >= 88) {
				ball.vy *= -bounce;
				ball.y = 88;
				ball.rotationSpeed *= 0.9;

				// 바닥에서 너무 느리면 살짝 튕겨올림
				if (Math.abs(ball.vy) < 0.8) {
					ball.vy = -Math.random() * 2 - 1;
					ball.vx += (Math.random() - 0.5) * 3;
				}
			}

			// 천장 충돌
			if (ball.y <= 2) {
				ball.vy *= -bounce;
				ball.y = 2;
			}

			// 장애물과 충돌 체크
			obstacles.value.forEach((obs) => {
				const dx = ball.x - obs.x;
				const dy = ball.y - obs.y;
				const distance = Math.sqrt(dx * dx + dy * dy);
				const collisionRadius = obs.type === "bumper" ? 4 : 3;

				if (distance < collisionRadius + 3) {
					const angle = Math.atan2(dy, dx);

					if (obs.type === "bumper") {
						// 범퍼는 공을 강하게 튕겨냄
						ball.vx += Math.cos(angle) * bumperBoost;
						ball.vy += Math.sin(angle) * bumperBoost;
						ball.rotationSpeed += (Math.random() - 0.5) * 20;
					} else {
						// 일반 장애물
						const normalX = dx / distance;
						const normalY = dy / distance;
						const dotProduct = ball.vx * normalX + ball.vy * normalY;

						ball.vx = (ball.vx - 2 * dotProduct * normalX) * bounce;
						ball.vy = (ball.vy - 2 * dotProduct * normalY) * bounce;
						ball.rotationSpeed += (Math.random() - 0.5) * 15;
					}

					// 겹침 해제
					const overlap = collisionRadius + 3 - distance;
					ball.x += Math.cos(angle) * overlap;
					ball.y += Math.sin(angle) * overlap;
				}
			});
		});

		// 공끼리 충돌 체크 (더 강한 반응)
		for (let i = 0; i < balls.value.length; i++) {
			for (let j = i + 1; j < balls.value.length; j++) {
				const ball1 = balls.value[i];
				const ball2 = balls.value[j];

				const dx = ball2.x - ball1.x;
				const dy = ball2.y - ball1.y;
				const distance = Math.sqrt(dx * dx + dy * dy);
				const minDistance = 6; // 충돌 반경

				if (distance < minDistance) {
					const angle = Math.atan2(dy, dx);
					const sin = Math.sin(angle);
					const cos = Math.cos(angle);

					// 회전 좌표계로 변환
					const vx1 = ball1.vx * cos + ball1.vy * sin;
					const vy1 = ball1.vy * cos - ball1.vx * sin;
					const vx2 = ball2.vx * cos + ball2.vy * sin;
					const vy2 = ball2.vy * cos - ball2.vx * sin;

					// 탄성 충돌 (운동량 보존)
					const newVx1 = vx2;
					const newVx2 = vx1;

					// 원래 좌표계로 변환
					ball1.vx = newVx1 * cos - vy1 * sin;
					ball1.vy = vy1 * cos + newVx1 * sin;
					ball2.vx = newVx2 * cos - vy2 * sin;
					ball2.vy = vy2 * cos + newVx2 * sin;

					// 회전에 영향
					ball1.rotationSpeed += (Math.random() - 0.5) * 10;
					ball2.rotationSpeed += (Math.random() - 0.5) * 10;

					// 충돌 후 약간의 가속 (더 역동적으로)
					const boostFactor = 1.1;
					ball1.vx *= boostFactor;
					ball1.vy *= boostFactor;
					ball2.vx *= boostFactor;
					ball2.vy *= boostFactor;

					// 겹침 해제
					const overlap = minDistance - distance;
					const moveX = (cos * overlap) / 2;
					const moveY = (sin * overlap) / 2;

					ball1.x -= moveX;
					ball1.y -= moveY;
					ball2.x += moveX;
					ball2.y += moveY;
				}
			}
		}

		requestAnimationFrame(animate);
	};

	requestAnimationFrame(animate);
};

const reset = () => {
	teams.value = [];
	members.value = [];
	memberInput.value = "";
	balls.value = [];
	showAnimation.value = false;
};

const resetTeams = () => {
	teams.value = [];
	balls.value = [];
	showAnimation.value = false;
};
</script>

<template>
	<div class="team-roulette">
		<h1 class="title">🎲 팀 룰렛</h1>

		<div class="input-section">
			<div class="member-input-group">
				<input
					v-model="memberInput"
					@keyup.enter="addMembers"
					type="text"
					placeholder="팀원 이름 입력 (쉼표 또는 스페이스로 구분)"
					class="member-input"
				/>
				<button @click="addMembers" class="btn btn-add">추가</button>
			</div>

			<div class="team-size-group">
				<label for="team-size">팀당 인원:</label>
				<input
					id="team-size"
					v-model.number="membersPerTeam"
					type="number"
					min="1"
					class="team-size-input"
				/>
			</div>
		</div>

		<div class="members-list" v-if="members.length > 0 && !showAnimation">
			<h3>팀원 목록 ({{ members.length }}명)</h3>
			<div class="members-grid">
				<div v-for="member in members" :key="member.id" class="member-chip">
					<span>{{ member.name }}</span>
					<button @click="removeMember(member.id)" class="remove-btn">×</button>
				</div>
			</div>
		</div>

		<div class="action-buttons">
			<button
				@click="spinRoulette"
				:disabled="isSpinning || members.length === 0"
				class="btn btn-spin"
				:class="{ spinning: isSpinning }"
			>
				{{ isSpinning ? "🎮 게임 진행 중..." : "🎮 팀 나누기 시작!" }}
			</button>

			<button
				v-if="teams.length > 0"
				@click="resetTeams"
				class="btn btn-reset-teams"
			>
				팀 재설정
			</button>

			<button v-if="members.length > 0" @click="reset" class="btn btn-reset">
				전체 초기화
			</button>
		</div>

		<!-- 핀볼 애니메이션 영역 -->
		<div v-if="showAnimation" class="pinball-container">
			<div class="pinball-stage">
				<div class="stage-background">
					<div
						v-for="(obstacle, index) in obstacles"
						:key="index"
						:class="['obstacle', obstacle.type]"
						:style="{
							left: `${obstacle.x}%`,
							top: `${obstacle.y}%`,
						}"
					></div>
				</div>

				<div
					v-for="ball in balls"
					:key="ball.id"
					class="ball"
					:style="{
						left: `${ball.x}%`,
						top: `${ball.y}%`,
						backgroundColor: ball.color,
						boxShadow: `0 0 20px ${ball.color}, 0 0 40px ${ball.color}40`,
						transform: `translate(-50%, -50%) rotate(${ball.rotation}deg)`,
					}"
				>
					<span class="ball-name">{{ ball.name }}</span>
				</div>
			</div>
			<div class="animation-overlay">
				<div class="animation-text">팀 배정 중...</div>
				<div class="progress-bar">
					<div class="progress-fill"></div>
				</div>
			</div>
		</div>

		<div v-if="teams.length > 0" class="teams-container">
			<h2>🎊 조 편성 결과</h2>
			<div class="teams-grid">
				<div
					v-for="(team, index) in teams"
					:key="index"
					class="team-card"
					:style="{
						borderColor: team.color,
						animationDelay: `${index * 0.1}s`,
					}"
				>
					<div class="team-header" :style="{ backgroundColor: team.color }">
						<h3>{{ index + 1 }}조</h3>
						<span class="team-count">{{ team.members.length }}명</span>
					</div>
					<div class="team-members">
						<div
							v-for="(member, mIndex) in team.members"
							:key="member.id"
							class="team-member"
							:style="{ animationDelay: `${index * 0.1 + mIndex * 0.05}s` }"
						>
							{{ member.name }}
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
* {
	box-sizing: border-box;
}

.team-roulette {
	width: 100%;
	max-width: 1600px;
	margin: 0 auto;
	padding: 2rem;
	display: flex;
	flex-direction: column;
	align-items: center;
}

.title {
	text-align: center;
	font-size: 2.5rem;
	margin-bottom: 2rem;
	color: #2c3e50;
	text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
	animation: titlePulse 2s ease-in-out infinite;
}

@keyframes titlePulse {
	0%,
	100% {
		transform: scale(1);
	}
	50% {
		transform: scale(1.05);
	}
}

.input-section {
	background: white;
	padding: 1.5rem;
	border-radius: 12px;
	box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
	margin-bottom: 2rem;
	width: 100%;
	max-width: 800px;
}

.member-input-group {
	display: flex;
	gap: 0.5rem;
	margin-bottom: 1rem;
}

.member-input {
	flex: 1;
	padding: 0.75rem 1rem;
	border: 2px solid #e0e0e0;
	border-radius: 8px;
	font-size: 1rem;
	transition: border-color 0.3s;
}

.member-input:focus {
	outline: none;
	border-color: #4ecdc4;
}

.team-size-group {
	display: flex;
	align-items: center;
	gap: 0.5rem;
}

.team-size-group label {
	font-weight: 600;
	color: #2c3e50;
}

.team-size-input {
	width: 80px;
	padding: 0.5rem;
	border: 2px solid #e0e0e0;
	border-radius: 8px;
	font-size: 1rem;
}

.members-list {
	background: white;
	padding: 1.5rem;
	border-radius: 12px;
	box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
	margin-bottom: 2rem;
	width: 100%;
	max-width: 800px;
}

.members-list h3 {
	margin-bottom: 1rem;
	color: #2c3e50;
}

.members-grid {
	display: flex;
	flex-wrap: wrap;
	gap: 0.5rem;
}

.member-chip {
	display: flex;
	align-items: center;
	gap: 0.5rem;
	background: #f0f0f0;
  color: black;
	padding: 0.5rem 1rem;
	border-radius: 20px;
	font-size: 0.9rem;
}

.remove-btn {
	background: #ff6b6b;
	color: white;
	border: none;
	border-radius: 50%;
	width: 20px;
	height: 20px;
	cursor: pointer;
	display: flex;
	align-items: center;
	justify-content: center;
	font-size: 1.2rem;
	line-height: 1;
	transition: background-color 0.3s;
}

.remove-btn:hover {
	background: #ff5252;
}

.action-buttons {
	display: flex;
	gap: 1rem;
	justify-content: center;
	margin-bottom: 2rem;
	flex-wrap: wrap;
}

.btn {
	padding: 1rem 2rem;
	border: none;
	border-radius: 8px;
	font-size: 1.1rem;
	font-weight: 600;
	cursor: pointer;
	transition: all 0.3s;
}

.btn-add {
	background: #4ecdc4;
	color: white;
	padding: 0.75rem 1.5rem;
}

.btn-add:hover {
	background: #45b8b0;
	transform: translateY(-2px);
}

.btn-spin {
	background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	color: white;
}

.btn-spin:hover:not(:disabled) {
	transform: translateY(-2px);
	box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.btn-spin:disabled {
	opacity: 0.6;
	cursor: not-allowed;
}

.btn-spin.spinning {
	animation: pulse 1s ease-in-out infinite;
}

@keyframes pulse {
	0%,
	100% {
		transform: scale(1);
		opacity: 1;
	}
	50% {
		transform: scale(1.05);
		opacity: 0.9;
	}
}

/* 핀볼 애니메이션 스타일 */
.pinball-container {
	position: relative;
	width: 100%;
	margin: 2rem 0;
	animation: slideDown 0.5s ease-out;
}

@keyframes slideDown {
	from {
		opacity: 0;
		transform: translateY(-50px);
	}
	to {
		opacity: 1;
		transform: translateY(0);
	}
}

.pinball-stage {
	position: relative;
	width: 100%;
	max-width: 1200px;
	aspect-ratio: 16 / 9;
	height: auto;
	min-height: 600px;
	margin: 0 auto;
	background: linear-gradient(180deg, #1a1a2e 0%, #16213e 100%);
	border-radius: 20px;
	overflow: hidden;
	box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3),
		inset 0 0 50px rgba(255, 255, 255, 0.05);
	border: 3px solid #0f3460;
}

.stage-background {
	position: absolute;
	width: 100%;
	height: 100%;
	background: radial-gradient(
			circle at 20% 30%,
			rgba(102, 126, 234, 0.1) 0%,
			transparent 50%
		),
		radial-gradient(
			circle at 80% 70%,
			rgba(118, 75, 162, 0.1) 0%,
			transparent 50%
		);
}

.obstacle {
	position: absolute;
	width: 35px;
	height: 35px;
	border-radius: 50%;
	transform: translate(-50%, -50%);
	transition: all 0.1s;
}

.obstacle.circle {
	background: radial-gradient(circle, #e94560 0%, #b83b5e 100%);
	box-shadow: 0 0 20px rgba(233, 69, 96, 0.5),
		inset 0 -5px 10px rgba(0, 0, 0, 0.3);
	animation: obstacleGlow 2s ease-in-out infinite;
}

.obstacle.bumper {
	background: radial-gradient(circle, #ffd93d 0%, #ff6b35 100%);
	box-shadow: 0 0 25px rgba(255, 217, 61, 0.7),
		inset 0 -5px 10px rgba(0, 0, 0, 0.3);
	animation: bumperPulse 1.5s ease-in-out infinite;
	border: 3px solid rgba(255, 255, 255, 0.4);
}

@keyframes obstacleGlow {
	0%,
	100% {
		box-shadow: 0 0 20px rgba(233, 69, 96, 0.5),
			inset 0 -5px 10px rgba(0, 0, 0, 0.3);
	}
	50% {
		box-shadow: 0 0 30px rgba(233, 69, 96, 0.8),
			inset 0 -5px 10px rgba(0, 0, 0, 0.3);
	}
}

@keyframes bumperPulse {
	0%,
	100% {
		transform: translate(-50%, -50%) scale(1);
		box-shadow: 0 0 25px rgba(255, 217, 61, 0.7),
			inset 0 -5px 10px rgba(0, 0, 0, 0.3);
	}
	50% {
		transform: translate(-50%, -50%) scale(1.15);
		box-shadow: 0 0 40px rgba(255, 217, 61, 1),
			inset 0 -5px 10px rgba(0, 0, 0, 0.3);
	}
}

.ball {
	position: absolute;
	width: 55px;
	height: 55px;
	border-radius: 50%;
	display: flex;
	align-items: center;
	justify-content: center;
	transition: all 0.016s linear;
	border: 3px solid rgba(255, 255, 255, 0.4);
	z-index: 10;
	background-image: radial-gradient(
		circle at 30% 30%,
		rgba(255, 255, 255, 0.4),
		transparent
	);
}

.ball-name {
	color: white;
	font-size: 0.7rem;
	font-weight: bold;
	text-shadow: 0 2px 4px rgba(0, 0, 0, 0.8);
	text-align: center;
	white-space: nowrap;
	overflow: hidden;
	text-overflow: ellipsis;
	max-width: 40px;
}

.animation-overlay {
	margin-top: 1rem;
	text-align: center;
}

.animation-text {
	font-size: 1.5rem;
	font-weight: bold;
	color: #667eea;
	text-shadow: 0 0 10px rgba(102, 126, 234, 0.5);
	animation: textGlow 1.5s ease-in-out infinite;
	margin-bottom: 1rem;
}

@keyframes textGlow {
	0%,
	100% {
		color: #667eea;
		text-shadow: 0 0 10px rgba(102, 126, 234, 0.5);
	}
	50% {
		color: #764ba2;
		text-shadow: 0 0 20px rgba(118, 75, 162, 0.8);
	}
}

.progress-bar {
	width: 100%;
	height: 8px;
	background: rgba(255, 255, 255, 0.1);
	border-radius: 10px;
	overflow: hidden;
	box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.2);
}

.progress-fill {
	height: 100%;
	background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
	border-radius: 10px;
	animation: progressAnimation 6s linear;
	box-shadow: 0 0 10px rgba(102, 126, 234, 0.5);
}

@keyframes progressAnimation {
	from {
		width: 0%;
	}
	to {
		width: 100%;
	}
}

.btn-reset-teams {
	background: #ffa07a;
	color: white;
}

.btn-reset-teams:hover {
	background: #ff8c5a;
	transform: translateY(-2px);
}

.btn-reset {
	background: #95a5a6;
	color: white;
}

.btn-reset:hover {
	background: #7f8c8d;
	transform: translateY(-2px);
}

.teams-container {
	animation: fadeIn 0.5s ease-in;
}

@keyframes fadeIn {
	from {
		opacity: 0;
		transform: translateY(20px);
	}
	to {
		opacity: 1;
		transform: translateY(0);
	}
}

.teams-container h2 {
	text-align: center;
	margin-bottom: 1.5rem;
	color: #2c3e50;
	font-size: 2rem;
}

.teams-container {
	width: 100%;
	max-width: 1200px;
}

.teams-grid {
	display: grid;
	grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
	gap: 1.5rem;
}

.team-card {
	background: white;
	border-radius: 12px;
	overflow: hidden;
	box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
	border: 3px solid;
	transition: transform 0.3s, box-shadow 0.3s;
	animation: cardReveal 0.6s ease-out backwards;
	opacity: 0;
	animation-fill-mode: forwards;
}

@keyframes cardReveal {
	0% {
		opacity: 0;
		transform: scale(0.5) rotate(-10deg);
	}
	60% {
		transform: scale(1.1) rotate(5deg);
	}
	100% {
		opacity: 1;
		transform: scale(1) rotate(0deg);
	}
}

.team-card:hover {
	transform: translateY(-10px) scale(1.02);
	box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.team-header {
	padding: 1rem;
	color: white;
	display: flex;
	justify-content: space-between;
	align-items: center;
	position: relative;
	overflow: hidden;
}

.team-header::before {
	content: "";
	position: absolute;
	top: -50%;
	left: -50%;
	width: 200%;
	height: 200%;
	background: linear-gradient(
		45deg,
		transparent,
		rgba(255, 255, 255, 0.1),
		transparent
	);
	transform: rotate(45deg);
	animation: shimmer 3s infinite;
}

@keyframes shimmer {
	0% {
		transform: translateX(-100%) translateY(-100%) rotate(45deg);
	}
	100% {
		transform: translateX(100%) translateY(100%) rotate(45deg);
	}
}

.team-header h3 {
	margin: 0;
	font-size: 1.5rem;
	text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.team-count {
	background: rgba(255, 255, 255, 0.3);
	padding: 0.25rem 0.75rem;
	border-radius: 12px;
	font-size: 0.9rem;
	backdrop-filter: blur(10px);
}

.team-members {
	padding: 1rem;
}

.team-member {
	padding: 0.75rem;
	margin-bottom: 0.5rem;
	background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
	border-radius: 8px;
	font-weight: 500;
	color: black;
	animation: memberFadeIn 0.4s ease-out backwards;
	transition: transform 0.2s, background 0.2s;
	box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

@keyframes memberFadeIn {
	from {
		opacity: 0;
		transform: translateX(-20px);
	}
	to {
		opacity: 1;
		transform: translateX(0);
	}
}

.team-member:hover {
	transform: translateX(5px);
	background: linear-gradient(135deg, #e9ecef 0%, #dee2e6 100%);
}

.team-member:last-child {
	margin-bottom: 0;
}

@media (max-width: 1400px) {
	.pinball-stage {
		max-width: 1000px;
		min-height: 500px;
	}
}

@media (max-width: 1024px) {
	.team-roulette {
		max-width: 100%;
	}

	.pinball-stage {
		max-width: 800px;
		min-height: 450px;
	}

	.input-section,
	.members-list {
		max-width: 700px;
	}
}

@media (max-width: 768px) {
	.team-roulette {
		padding: 1rem;
	}

	.title {
		font-size: 2rem;
	}

	.pinball-stage {
		min-height: 400px;
		aspect-ratio: 4 / 3;
	}

	.ball {
		width: 40px;
		height: 40px;
	}

	.ball-name {
		font-size: 0.6rem;
	}

	.obstacle {
		width: 25px;
		height: 25px;
	}

	.input-section,
	.members-list,
	.teams-container {
		max-width: 100%;
	}

	.teams-grid {
		grid-template-columns: 1fr;
	}

	.action-buttons {
		flex-direction: column;
		width: 100%;
	}

	.btn {
		width: 100%;
	}
}
</style>
