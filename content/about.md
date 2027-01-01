+++
title = "关于我"
description = "鬼鬼Coen 的乌托邦"
draft = false
+++

<style>
  main h1, .page-title, .post-title {
    color: rgb(23, 90, 214);
  }
  .guico-about-card {
    background-color: #4f7b9e;
    color: #ffffff;
    padding: 28px 32px;
    border-radius: 4px;
    line-height: 1.8;
    font-size: 1rem;
    width: 100%;
    box-sizing: border-box;
  }
  .guico-about-card p {
    margin: 0;
  }
  .guico-about-head {
    margin-bottom: 22px;
  }
  .guico-about-name {
    color: rgb(255, 238, 0);
    font-weight: bold;
  }
  .guico-about-body {
    display: flex;
    flex-direction: row;
    align-items: flex-start;
    justify-content: space-between;
    gap: 24px;
    width: 100%;
    box-sizing: border-box;
  }
  .guico-about-left {
    flex: 1 1 auto;
    min-width: 0;
  }
  .guico-about-rows {
    display: flex;
    flex-direction: column;
    gap: 14px;
    margin-bottom: 28px;
  }
  .guico-about-row {
    display: flex;
    align-items: flex-start;
    gap: 10px;
  }
  .guico-about-label {
    display: inline-flex;
    align-items: center;
    min-width: 104px;
    flex-shrink: 0;
    white-space: nowrap;
  }
  .guico-about-icon {
    height: 1.15em;
    width: auto;
    vertical-align: -0.2em;
    margin-right: 6px;
    display: inline-block;
  }
  .guico-about-colon {
    flex-shrink: 0;
  }
  .guico-about-value {
    flex: 1 1 auto;
    min-width: 0;
    word-break: break-word;
  }
  .guico-about-list {
    margin: 4px 0 0 0;
    padding-left: 18px;
  }
  .guico-about-avatar-box {
    width: 190px;
    height: 190px;
    min-width: 190px;
    min-height: 190px;
    flex-shrink: 0;
    margin-top: -62px;
    border-radius: 50%;
    border: 5px solid #244761;
    background-color: #2f5470;
    overflow: hidden;
    box-sizing: border-box;
  }
  .guico-about-avatar-img {
    width: 100% !important;
    height: 100% !important;
    object-fit: cover;
    display: block;
    margin: 0 !important;
    border: none !important;
    border-radius: 0 !important;
  }
  @media (max-width: 680px) {
    .guico-about-body {
      flex-direction: column-reverse;
      align-items: flex-start;
    }
    .guico-about-avatar-box {
      width: 150px;
      height: 150px;
      min-width: 150px;
      min-height: 150px;
      margin-top: 0;
    }
  }
</style>

<div class="guico-about-card">
  <div class="guico-about-head">
    <p>欢迎！</p>
    <p><span class="guico-about-name">鬼鬼Coen</span> | 马来西亚 | 18岁 | ENTJ-A</p>
  </div>
  <div class="guico-about-body">
    <div class="guico-about-left">
      <div class="guico-about-rows">
        <div class="guico-about-row">
          <span class="guico-about-label"><img src="/images/duck.gif" alt="icon" class="guico-about-icon" />关于我</span>
          <span class="guico-about-colon">:</span>
          <span class="guico-about-value">一个活在自己世界里的废青</span>
        </div>
        <div class="guico-about-row">
          <span class="guico-about-label"><img src="/images/duck.gif" alt="icon" class="guico-about-icon" />在这里</span>
          <span class="guico-about-colon">:</span>
          <div class="guico-about-value">
            <span>你可以看到</span>
            <ul class="guico-about-list">
              <li>游戏</li>
              <li>食物</li>
              <li>日常</li>
              <li>音乐</li>
            </ul>
          </div>
        </div>
        <div class="guico-about-row">
          <span class="guico-about-label"><img src="/images/duck.gif" alt="icon" class="guico-about-icon" />游戏</span>
          <span class="guico-about-colon">:</span>
          <span class="guico-about-value">Planet Coaster 1&amp;2 , Planet Zoo 1&amp;2<br>Identity V, Genshin Impact, Minecraft</span>
        </div>
      </div>
      <p>有缘刷到这里的话，请自行探索鬼鬼的乌托邦吧</p>
    </div>
    <div class="guico-about-avatar-box">
      <img src="/images/coen.jpg" alt="鬼鬼Coen" class="guico-about-avatar-img" />
    </div>
  </div>
</div>