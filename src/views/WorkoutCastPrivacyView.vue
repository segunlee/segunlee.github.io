<template>
  <section class="section">
    <main class="legal">
      <h1>개인정보 처리방침 — 운동 캘린더 (WorkoutCast)</h1>
      <p>시행일: 2026-12-01</p>
      <p>운동 캘린더("앱")는 사용자의 개인정보를 수집·저장·전송하지 않습니다.</p>

      <h2>접근하는 데이터</h2>
      <ul>
        <li><strong>건강(HealthKit) 데이터</strong>: 운동 기록(종류, 시간, 거리, 칼로리, 평균 심박)을 <strong>읽기 전용</strong>으로 조회합니다.</li>
        <li><strong>캘린더</strong>: 전용 캘린더("운동 기록")에 운동 이벤트를 생성·수정·삭제합니다.</li>
        <li><strong>알림</strong>: 새 운동이 추가되었을 때 기기 내 로컬 알림을 표시합니다.</li>
      </ul>

      <h2>데이터 처리</h2>
      <ul>
        <li>모든 처리는 사용자의 기기 안에서만 이루어지며, 별도의 서버가 없습니다.</li>
        <li>건강 데이터는 캘린더 이벤트를 만드는 용도로만 사용되며 광고, 분석, 제3자 제공에 사용되지 않습니다.</li>
        <li>캘린더 이벤트는 사용자가 설정한 캘린더 계정(예: iCloud)을 통해 Apple의 동기화 기능으로 사용자의 다른 기기에 전달될 수 있습니다. 이는 앱이 아닌 Apple 서비스에 의해 처리됩니다.</li>
        <li>앱 설정은 기기의 UserDefaults에만 저장됩니다.</li>
      </ul>

      <h2>추적</h2>
      <p>앱은 사용자를 추적하지 않으며 어떠한 분석/광고 SDK도 포함하지 않습니다.</p>

      <h2>권한 철회</h2>
      <p>설정 &gt; 개인정보 보호 및 보안 &gt; 건강 / 캘린더에서 언제든지 접근 권한을 변경할 수 있습니다.</p>

      <h2>문의</h2>
      <p><a href="mailto:segunleedev@gmail.com">segunleedev@gmail.com</a></p>
    </main>
  </section>

  <footer class="footer">
    <div>© 2026 LEE SEGUN. All rights reserved.</div>
    <div><RouterLink to="/workoutcast">Back to WorkoutCast</RouterLink></div>
  </footer>
</template>
