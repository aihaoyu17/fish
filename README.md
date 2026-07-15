# fish
小学期实践项目
"""
优雅五子棋 · 最终美化版 — 基于 Pygame
"""

import sys
import math
import struct
import array
import pygame

# ==================== 常量配置 ====================
# 窗口尺寸（加宽右侧面板空间）
WINDOW_WIDTH  = 830
WINDOW_HEIGHT = 720
WINDOW_TITLE  = "优雅五子棋"

# 棋盘
BOARD_SIZE = 15
CELL_SIZE  = 36

# 棋盘在窗口中的布局
BOARD_LEFT   = 28          # 棋盘左边缘距窗口左边
BOARD_TOP    = 42          # 棋盘上边缘距窗口顶边
BOARD_BORDER = 22          # 边框总厚度

# ── 柔和木色调色板 ──
COLOR_BG          = (235, 228, 215)   # 全局背景（暖奶油）
COLOR_BOARD_FACE  = (224, 198, 155)   # 棋盘面板（柔和木色）
COLOR_GRID_LINE   = (88,  70,  48)    # 网格线色
COLOR_STAR_DOT    = (68,  50,  30)    # 星位点色
COLOR_COORD_TEXT  = (138, 112, 82)    # 坐标标注色

# 棋盘边框（三层木框）
COLOR_FRAME_OUTER  = (128, 96, 64)
COLOR_FRAME_MID    = (168, 136, 98)
COLOR_FRAME_INNER   = (196, 163, 118)
COLOR_FRAME_SHADOW  = (78, 58, 32)

# 棋子
COLOR_BLACK      = (40, 40, 40)
COLOR_WHITE      = (250, 250, 245)
COLOR_HIGHLIGHT  = (218, 78, 78)

# 面板
COLOR_PANEL_BG    = (215, 195, 168, 45)
COLOR_PANEL_LINE  = (168, 140, 112)

# ── 面板布局常量 ──
PANEL_GAP          = 22   # 棋盘外框与面板之间的间距
PANEL_RIGHT_MARGIN = 16   # 面板右侧窗口边距
PANEL_H_PAD        = 6    # 面板内部水平 padding
PANEL_TOP_MARGIN   = 26   # 面板内容区顶部偏移
PANEL_BOTTOM_MARGIN= 24   # 面板底部留白

MODE_BTN_HEIGHT    = 32   # 模式切换按钮高度
MODE_BTN_GAP       = 8    # 模式按钮间距
MODE_LABEL_TOP     = 12   # 模式标签区高度
MODE_BELOW         = 24   # 模式按钮区下方间距

SEP_MARGIN         = 10   # 分隔线水平边距
SEP_BELOW          = 14   # 分隔线下方间距

DOT_RADIUS         = 10   # 回合指示棋子半径
DOT_LEFT           = 16   # 回合指示棋子左边距
DOT_TEXT_GAP       = 10   # 棋子到文字间距
TURN_BELOW         = 22   # 回合指示下方间距

STAT_LEFT          = 10   # 统计文本左边距
STAT_BELOW         = 22   # 统计文本下方间距

AI_SECTION_H       = 26   # AI 状态行高度

FUNC_BTN_H_PAD     = 8    # 功能按钮水平 padding
FUNC_BTN_HEIGHT    = 40   # 功能按钮高度
FUNC_BTN_GAP       = 18   # 功能按钮间距

# ── 棋盘配色主题 ──
THEMES = {
    "wood": {
        "name": "木纹",
        "bg":           (235, 228, 215),
        "board_face":   (224, 198, 155),
        "grid_line":    (88,  70,  48),
        "star_dot":     (68,  50,  30),
        "coord_text":   (138, 112, 82),
        "frame_outer":  (128, 96,  64),
        "frame_mid":    (168, 136, 98),
        "frame_inner":  (196, 163, 118),
        "frame_shadow": (78,  58,  32),
        "panel_bg":     (215, 195, 168, 45),
        "panel_line":   (168, 140, 112),
    },
    "elegant": {
        "name": "素雅",
        "bg":           (245, 240, 233),
        "board_face":   (232, 222, 206),
        "grid_line":    (140, 125, 105),
        "star_dot":     (120, 105, 85),
        "coord_text":   (165, 148, 125),
        "frame_outer":  (175, 160, 135),
        "frame_mid":    (200, 188, 165),
        "frame_inner":  (220, 210, 190),
        "frame_shadow": (130, 115, 95),
        "panel_bg":     (228, 215, 198, 45),
        "panel_line":   (185, 168, 145),
    },
    "dark": {
        "name": "深色",
        "bg":           (38,  38,  43),
        "board_face":   (52,  48,  43),
        "grid_line":    (120, 110, 100),
        "star_dot":     (160, 150, 140),
        "coord_text":   (140, 130, 120),
        "frame_outer":  (28,  24,  20),
        "frame_mid":    (42,  36,  30),
        "frame_inner":  (55,  48,  40),
        "frame_shadow": (18,  16,  13),
        "panel_bg":     (50,  45,  40, 45),
        "panel_line":   (100, 90,  80),
    },
}

# ── 时间控制（秒）──
TIME_OPTIONS = [60, 180, 300, 600, 0]   # 0 表示不限时
TIME_LABELS  = {60: "1 分钟", 180: "3 分钟", 300: "5 分钟", 600: "10 分钟", 0: "不限时"}
DEFAULT_TIME  = 300   # 默认 5 分钟

# ── 对局时长称号阈值（秒）──
TITLE_THRESHOLDS = [
    (60,   "★ 闪电战大师"),
    (180,  "◆ 速攻高手"),
    (300,  "● 稳健棋手"),
    (600,  "▲ 深思熟虑"),
    (float("inf"), "■ 持久战专家"),
]

# ── 动画时长（帧）──
ANIM_DURATION_FRAMES = 15

# ==================== 音效生成 ====================
def _make_wav_bytes(samples_list, sample_rate=22050):
    """将 16-bit 采样列表打包为 WAV 字节"""
    n = len(samples_list)
    data_size = n * 2
    header = struct.pack(
        '<4sI4s4sIHHIIHH4sI',
        b'RIFF', 36 + data_size, b'WAVE', b'fmt ',
        16, 1, 1, sample_rate, sample_rate * 2, 2, 16,
        b'data', data_size
    )
    return header + array.array('h', samples_list).tobytes()

def _gen_place_sound(sample_rate=22050):
    """落子音：短促点击"""
    dur_ms = 60
    freq   = 1100
    n = int(sample_rate * dur_ms / 1000)
    samples = []
    for i in range(n):
        t = i / sample_rate
        env = math.exp(-8.0 * i / n)
        val = int(22000 * math.sin(2 * math.pi * freq * t) * env)
        samples.append(val)
    return _make_wav_bytes(samples, sample_rate)

def _gen_win_sound(sample_rate=22050):
    """胜利音：上行琶音 C5-E5-G5-C6"""
    notes = [(523, 120), (659, 120), (784, 120), (1047, 300)]
    all_samples = []
    for freq, dur_ms in notes:
        n = int(sample_rate * dur_ms / 1000)
        for i in range(n):
            t = i / sample_rate
            env = math.exp(-2.5 * i / n)
            val = int(20000 * math.sin(2 * math.pi * freq * t) * env)
            all_samples.append(val)
    return _make_wav_bytes(all_samples, sample_rate)

def _gen_lose_sound(sample_rate=22050):
    """失败音：下行音"""
    notes = [(494, 120), (392, 120), (330, 120), (262, 300)]
    all_samples = []
    for freq, dur_ms in notes:
        n = int(sample_rate * dur_ms / 1000)
        for i in range(n):
            t = i / sample_rate
            env = math.exp(-2.0 * i / n)
            val = int(18000 * math.sin(2 * math.pi * freq * t) * env)
            all_samples.append(val)
    return _make_wav_bytes(all_samples, sample_rate)

def _gen_warn_sound(sample_rate=22050):
    """超时警告音：短促双音"""
    all_samples = []
    for freq in (880, 660):
        dur_ms = 80
        n = int(sample_rate * dur_ms / 1000)
        for i in range(n):
            t = i / sample_rate
            env = math.exp(-3.0 * i / n)
            val = int(14000 * math.sin(2 * math.pi * freq * t) * env)
            all_samples.append(val)
    return _make_wav_bytes(all_samples, sample_rate)


# ==================== GomokuGame ====================
class GomokuGame:
    """五子棋游戏主类 — 管理全部状态、逻辑与渲染"""

    @staticmethod
    def _get_cjk_fonts():
        """返回系统可用的中文字体候选列表，SysFont 会按顺序尝试"""
        available = set(pygame.font.get_fonts())
        candidates = [
            "SimHei", "Microsoft YaHei", "Noto Sans CJK SC",
            "WenQuanYi Micro Hei", "Noto Sans SC", "Source Han Sans SC",
            "PingFang SC", "Heiti SC", "STHeiti", "SimSun", "FangSong",
        ]
        # 只返回 SysFont 已知可查的候选（合并 get_fonts 和硬编码列表）
        matched = [n for n in candidates if n in available]
        # 兜底：直接传全部候选，SysFont 有系统级查找能力
        return matched if matched else candidates

    def __init__(self):
        pygame.init()
        pygame.mixer.init(frequency=22050, size=-16, channels=1, buffer=512)
        self.screen = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
        pygame.display.set_caption(WINDOW_TITLE)
        self.clock = pygame.time.Clock()
        self._ticks_start = pygame.time.get_ticks()   # 动画时间基准

        # ── 加载 / 生成音效 ──
        self.sound_place = pygame.mixer.Sound(buffer=_gen_place_sound())
        self.sound_win   = pygame.mixer.Sound(buffer=_gen_win_sound())
        self.sound_lose  = pygame.mixer.Sound(buffer=_gen_lose_sound())
        self.sound_warn  = pygame.mixer.Sound(buffer=_gen_warn_sound())
        self._warn_played = False

        # ── 字体（含 CJK fallback）──
        font_names = self._get_cjk_fonts()
        self.mega_font   = pygame.font.SysFont(font_names, 52, bold=True)
        self.title_font  = pygame.font.SysFont(font_names, 24, bold=True)
        self.big_font    = pygame.font.SysFont(font_names, 36, bold=True)
        self.font        = pygame.font.SysFont(font_names, 22)
        self.small_font  = pygame.font.SysFont(font_names, 16)
        self.tiny_font   = pygame.font.SysFont(font_names, 13)
        self.micro_font  = pygame.font.SysFont(font_names, 12)
        self.coord_font  = pygame.font.SysFont("Arial", 10, bold=True)

        # 布局计算
        half = CELL_SIZE // 2
        self.board_offset_x = BOARD_LEFT + BOARD_BORDER + half
        self.board_offset_y = BOARD_TOP  + BOARD_BORDER + half

        # ── 预渲染棋子阴影（避免逐帧逐颗创建 Surface）──
        self._shadow_srf    = self._build_shadow_surface()
        self._hl_black_srf  = self._build_highlight_surface((175, 175, 175, 120))
        self._hl_white_srf  = self._build_highlight_surface((255, 255, 255, 200))
        self._ref_black_srf = self._build_reflection_surface((60, 60, 60, 45))
        self._ref_white_srf = self._build_reflection_surface((200, 195, 185, 40))

        # 游戏状态 — 必须在 reset_game() 之前初始化
        self.mode         = "pvp"
        self.difficulty   = "medium"        # "easy" / "medium" / "hard"
        self.human_choice = 1               # 用户选择：1=执黑 / 2=执白 / 0=随机
        self.human_player = 1               # 运行时：人类棋子编号
        self.ai_player    = 2               # 运行时：AI 棋子编号
        self.ai_delay     = 0
        self.game_state   = "menu"          # "menu" 或 "playing"
        self.win_positions   = []           # 获胜的 5 个棋子坐标
        self._ai_first_move = False         # PvE 人执白时，开局 AI 需走第一步

        # ── 主题 / 时间 / 动画 ──
        self.theme          = "wood"        # 当前主题 key
        self.time_control   = DEFAULT_TIME  # 每方限时（秒），0 不限
        self.black_time_ms  = 0             # 运行时毫秒剩余
        self.white_time_ms  = 0
        self._last_tick     = 0             # 上一帧 tick
        self.animations     = []            # [{row, col, player, frame}]
        self._game_start_tick = 0           # 对局开始时刻
        self._game_title    = ""            # 对局时长称号

        self.reset_game()

        # 鼠标 / 按钮
        self.mouse_x       = 0
        self.mouse_y       = 0
        self.buttons       = {}        # {name: pygame.Rect}
        self.button_hover  = None

        # 短暂提示
        self.toast_message = None
        self.toast_timer   = 0

    # ================================================================
    #  游戏状态管理
    # ================================================================
    def reset_game(self):
        """重置到初始状态"""
        self.board          = [[0]*BOARD_SIZE for _ in range(BOARD_SIZE)]
        self.last_move      = None
        self.game_over      = False
        self.winner         = None
        self.win_positions  = []
        self.move_history   = []
        self.toast_message  = None
        self.toast_timer    = 0
        self.ai_delay       = 0
        self._ticks_start   = pygame.time.get_ticks()   # 重置动画基准
        self.animations     = []
        self._warn_played   = False
        self._game_title    = ""

        # ── 计时器初始化 ──
        if self.time_control > 0:
            self.black_time_ms = self.time_control * 1000
            self.white_time_ms = self.time_control * 1000
        else:
            self.black_time_ms = 0  # 不限时
            self.white_time_ms = 0
        self._last_tick     = pygame.time.get_ticks()
        self._game_start_tick = self._last_tick

        # ── 先后手处理 ──
        import random
        if self.mode == "pve":
            if self.human_choice == 0:
                self.human_player = random.choice([1, 2])
            else:
                self.human_player = self.human_choice
            self.ai_player = 3 - self.human_player
        else:
            self.human_player = 1
            self.ai_player = 2
        self.current_player = 1   # 黑棋永远先走

        # PvE 人执白 → AI 走第一步
        self._ai_first_move = (self.mode == "pve" and self.human_player == 2)
        if self._ai_first_move:
            self.ai_delay = 15

    # ================================================================
    #  游戏逻辑
    # ================================================================
    def get_clicked_cell(self, mx, my):
        """鼠标坐标 → 棋盘 (row,col)，或 None"""
        col = round((mx - self.board_offset_x) / CELL_SIZE)
        row = round((my - self.board_offset_y) / CELL_SIZE)
        if not (0 <= row < BOARD_SIZE and 0 <= col < BOARD_SIZE):
            return None
        cx = self.board_offset_x + col * CELL_SIZE
        cy = self.board_offset_y + row * CELL_SIZE
        if ((mx - cx)**2 + (my - cy)**2)**0.5 < CELL_SIZE * 0.45:
            return row, col
        return None

    def place_piece(self, row, col):
        """落子。返回 True 表示成功"""
        if self.game_over or self.board[row][col] != 0:
            return False
        self.board[row][col] = self.current_player
        self.last_move = (row, col)
        self.move_history.append((row, col, self.current_player))

        # ── 触发落子动画 ──
        self.animations.append({
            'row': row, 'col': col, 'player': self.current_player,
            'frame': 0
        })
        # ── 落子音效 ──
        self.sound_place.play()

        if self._check_win(row, col):
            self.game_over = True
            self.winner = self.current_player
            # ── 结算称号 ──
            elapsed = (pygame.time.get_ticks() - self._game_start_tick) / 1000.0
            for threshold, title in TITLE_THRESHOLDS:
                if elapsed < threshold:
                    self._game_title = title
                    break
            # ── 胜利 / 失败音效（PvE 区分人类）──
            if self.mode == "pve":
                if self.winner == self.human_player:
                    self.sound_win.play()
                else:
                    self.sound_lose.play()
            else:
                self.sound_win.play()
        elif self._is_board_full():
            self.game_over = True
            self.winner = None
        else:
            self.current_player = 3 - self.current_player
        return True

    def undo_move(self):
        """悔棋。

        PvP 模式：撤销上一手（无论黑白），轮到上一位玩家。
        PvE 模式：撤销「玩家最后一步 + AI 最后一步」作为一个回合；
                   若 AI 尚未响应（奇数步），仅撤销玩家最后一步并取消 AI 计时。
        """
        if not self.move_history:
            self._toast("没有棋子可悔")
            return False

        # ── PvE 模式 ──
        if self.mode == "pve":
            # 清除游戏结束状态
            if self.game_over:
                self.game_over = False
                self.winner = None
                self.win_positions = []

            total = len(self.move_history)
            # 偶数步：玩家+AI 配对的完整回合 → 撤销 2 步
            # 奇数步：对手尚未响应 → 撤销 1 步（仅最后一步）
            undo_count = 2 if total % 2 == 0 else 1

            for _ in range(undo_count):
                if not self.move_history:
                    break
                r, c, _ = self.move_history.pop()
                self.board[r][c] = 0

            self.current_player = self.human_player
            self.last_move = self.move_history[-1][:2] if self.move_history else None
            self.ai_delay = 0
            self._ai_first_move = (self.mode == "pve" and self.human_player == 2
                                   and not self.move_history)
            self._toast("悔棋成功")
            return True

        # ── PvP 模式 ──
        if self.game_over:
            self.game_over = False
            self.winner = None
            self.win_positions = []

        # 撤销最后一步，恢复到该玩家落子前的状态（让同一方重试）
        r, c, undone_player = self.move_history.pop()
        self.board[r][c] = 0
        self.current_player = undone_player
        self.last_move = self.move_history[-1][:2] if self.move_history else None
        self._toast("悔棋成功")
        return True

    def _toast(self, msg):
        self.toast_message = msg
        self.toast_timer = 90

    def _check_win(self, row, col):
        p = self.board[row][col]
        for dr, dc in ((0,1),(1,0),(1,1),(1,-1)):
            positions = [(row, col)]
            for step in range(1, 5):
                r = row + dr * step
                c = col + dc * step
                if 0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE and self.board[r][c] == p:
                    positions.append((r, c))
                else:
                    break
            for step in range(1, 5):
                r = row - dr * step
                c = col - dc * step
                if 0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE and self.board[r][c] == p:
                    positions.append((r, c))
                else:
                    break
            if len(positions) >= 5:
                self.win_positions = positions
                return True
        return False

    def _is_board_full(self):
        return all(self.board[r][c]!=0 for r in range(BOARD_SIZE) for c in range(BOARD_SIZE))

    # ================================================================
    #  计时器相关
    # ================================================================
    def _update_timer(self):
        """每帧调用：更新当前玩家倒计时，超时判负"""
        if self.game_over or self.time_control == 0:
            self._last_tick = pygame.time.get_ticks()
            return
        now = pygame.time.get_ticks()
        dt = now - self._last_tick
        self._last_tick = now
        if dt > 500:   # 防止切窗口导致大量扣时
            dt = 16

        if self.current_player == 1:
            self.black_time_ms = max(self.black_time_ms - dt, 0)
            if self.black_time_ms == 0:
                self._timeout(1)
        else:
            self.white_time_ms = max(self.white_time_ms - dt, 0)
            if self.white_time_ms == 0:
                self._timeout(2)

        # 警告音（剩余 10 秒内）
        if not self._warn_played:
            t = self.black_time_ms if self.current_player == 1 else self.white_time_ms
            if 0 < t <= 10000:
                self.sound_warn.play()
                self._warn_played = True

    def _timeout(self, player):
        """player 超时，对方获胜"""
        self.game_over = True
        self.winner = 3 - player
        name = "黑棋" if player == 1 else "白棋"
        self._toast(f"{name} 超时！")
        if self.mode == "pve":
            if self.winner == self.human_player:
                self.sound_win.play()
            else:
                self.sound_lose.play()
        else:
            self.sound_win.play()

    @staticmethod
    def _format_time(ms):
        """毫秒 → mm:ss 字符串"""
        if ms <= 0:
            return "00:00"
        total_sec = ms // 1000
        m = total_sec // 60
        s = total_sec % 60
        return f"{m:02d}:{s:02d}"

    # ================================================================
    #  AI 逻辑 — 三种难度
    # ================================================================
    def _eval_pos(self, r, c, player):
        """评估在 (r,c) 放置 player 棋子的价值（四方向连子分析）"""
        score = 0
        for dr, dc in ((0,1),(1,0),(1,1),(1,-1)):
            cnt, open_ends = 1, 0
            for step in range(1, 5):
                nr, nc = r + dr * step, c + dc * step
                if 0 <= nr < BOARD_SIZE and 0 <= nc < BOARD_SIZE:
                    v = self.board[nr][nc]
                    if v == player:
                        cnt += 1
                    elif v == 0:
                        open_ends += 1
                        break
                    else:
                        break
                else:
                    break
            for step in range(1, 5):
                nr, nc = r - dr * step, c - dc * step
                if 0 <= nr < BOARD_SIZE and 0 <= nc < BOARD_SIZE:
                    v = self.board[nr][nc]
                    if v == player:
                        cnt += 1
                    elif v == 0:
                        open_ends += 1
                        break
                    else:
                        break
                else:
                    break
            if cnt >= 5:       score += 100000
            elif cnt == 4:     score += 10000 if open_ends == 2 else 1500
            elif cnt == 3:     score += 1200  if open_ends == 2 else 200
            elif cnt == 2:     score += 120   if open_ends == 2 else 20
            elif cnt == 1:     score += 15    if open_ends == 2 else 3
        return score

    def _ai_easy(self):
        """简单级 AI：在有邻居的空位中随机落子"""
        import random
        candidates = []
        for r in range(BOARD_SIZE):
            for c in range(BOARD_SIZE):
                if self.board[r][c] != 0:
                    continue
                has_neighbor = False
                for dr in range(-2, 3):
                    for dc in range(-2, 3):
                        nr, nc = r + dr, c + dc
                        if 0 <= nr < BOARD_SIZE and 0 <= nc < BOARD_SIZE and self.board[nr][nc] != 0:
                            has_neighbor = True
                            break
                    if has_neighbor:
                        break
                if has_neighbor:
                    candidates.append((r, c))
        if candidates:
            return random.choice(candidates)
        # 空棋盘：从中心 3×3 区域随机选
        center_candidates = [(r, c) for r in range(6, 9) for c in range(6, 9)]
        return random.choice(center_candidates)

    def _ai_medium(self):
        """中等级 AI：优先防守，大幅拦截玩家连子"""
        best_score = -1
        best_move  = None
        for r in range(BOARD_SIZE):
            for c in range(BOARD_SIZE):
                if self.board[r][c] != 0:
                    continue
                has_neighbor = False
                for dr in range(-2, 3):
                    for dc in range(-2, 3):
                        nr, nc = r + dr, c + dc
                        if 0 <= nr < BOARD_SIZE and 0 <= nc < BOARD_SIZE and self.board[nr][nc] != 0:
                            has_neighbor = True
                            break
                    if has_neighbor:
                        break
                if not has_neighbor:
                    continue

                human_score = self._eval_pos(r, c, self.human_player)
                ai_score    = self._eval_pos(r, c, self.ai_player)
                # 防守优先：玩家威胁权重极高，AI 进攻权重较低
                total = human_score * 2.8 + ai_score * 0.4
                if total > best_score:
                    best_score = total
                    best_move  = (r, c)
        if best_move:
            return best_move
        # 空棋盘：中心附近随机
        import random
        return random.choice([(r, c) for r in range(6, 9) for c in range(6, 9)])

    def _ai_hard(self):
        """困难级 AI：兼顾攻守 + 中心点位加权 + 多条件判断"""
        best_score = -1
        best_move  = None
        center = BOARD_SIZE // 2
        for r in range(BOARD_SIZE):
            for c in range(BOARD_SIZE):
                if self.board[r][c] != 0:
                    continue
                has_neighbor = False
                for dr in range(-2, 3):
                    for dc in range(-2, 3):
                        nr, nc = r + dr, c + dc
                        if 0 <= nr < BOARD_SIZE and 0 <= nc < BOARD_SIZE and self.board[nr][nc] != 0:
                            has_neighbor = True
                            break
                    if has_neighbor:
                        break
                if not has_neighbor:
                    continue

                human_score = self._eval_pos(r, c, self.human_player)
                ai_score    = self._eval_pos(r, c, self.ai_player)

                # 中心加权：越靠近中心分值越高
                center_bonus = (7 - abs(center - r)) * (7 - abs(center - c)) * 0.5

                # 抢占关键点位：若某方向玩家已有 3 连，AI 在此落子有额外奖励
                block_bonus = 0
                if human_score >= 5000:    # 玩家已形成 4 连威胁
                    block_bonus = 50000

                total = human_score * 1.2 + ai_score * 1.1 + center_bonus + block_bonus
                if total > best_score:
                    best_score = total
                    best_move  = (r, c)
        if best_move:
            return best_move
        import random
        return random.choice([(r, c) for r in range(6, 9) for c in range(6, 9)])

    def _ai_play(self):
        """AI 落子：根据 current_player 与 ai_player 判断是否轮到 AI"""
        if self.game_over or self.mode != "pve":
            return
        if self.current_player != self.ai_player:
            return
        if self.difficulty == "easy":
            move = self._ai_easy()
        elif self.difficulty == "medium":
            move = self._ai_medium()
        else:  # hard
            move = self._ai_hard()
        if move:
            self.place_piece(*move)
        self._ai_first_move = False

    # ================================================================
    #  预渲染缓存
    # ================================================================
    @staticmethod
    def _build_shadow_surface():
        """预渲染棋子投影 Surface（全棋盘共用一份）"""
        R  = CELL_SIZE // 2 - 2
        sw = R * 2 + 8
        srf = pygame.Surface((sw, sw), pygame.SRCALPHA)
        for dx, dy, alpha in [(2, 4, 42), (3, 5, 30), (4, 6, 18),
                              (5, 7, 10), (5, 8, 6)]:
            pygame.draw.circle(srf, (0, 0, 0, alpha), (R + dx, R + dy), R)
        return srf

    @staticmethod
    def _build_highlight_surface(color):
        """预渲染高光 Surface"""
        R    = CELL_SIZE // 2 - 2
        hl_r = max(R // 3, 3)
        s = hl_r * 2 + 2
        srf = pygame.Surface((s, s), pygame.SRCALPHA)
        pygame.draw.circle(srf, color, (hl_r + 1, hl_r + 1), hl_r)
        return srf

    @staticmethod
    def _build_reflection_surface(color):
        """预渲染右下角反光 Surface"""
        R    = CELL_SIZE // 2 - 2
        ref_r = max(R // 4, 2)
        s = ref_r * 2 + 2
        srf = pygame.Surface((s, s), pygame.SRCALPHA)
        pygame.draw.circle(srf, color, (ref_r + 1, ref_r + 1), ref_r)
        return srf

    # ================================================================
    #  绘制 — 棋盘
    # ================================================================
    def _theme_color(self, key):
        """获取当前主题的颜色值"""
        t = THEMES.get(self.theme, THEMES["wood"])
        return t.get(key, (0, 0, 0))

    def _panel_x(self):
        """右侧面板起始 X"""
        grid_px = (BOARD_SIZE - 1) * CELL_SIZE
        face_r  = self.board_offset_x + CELL_SIZE // 2 + grid_px
        return face_r + BOARD_BORDER + PANEL_GAP

    def _draw_board(self):
        """绘制仿真实木棋盘（柔和配色、多层立体边框）"""
        half = CELL_SIZE//2
        gp   = (BOARD_SIZE-1)*CELL_SIZE

        # ── 主题颜色 ──
        board_face  = self._theme_color("board_face")
        grid_line   = self._theme_color("grid_line")
        star_dot    = self._theme_color("star_dot")
        coord_text  = self._theme_color("coord_text")
        frame_outer = self._theme_color("frame_outer")
        frame_mid   = self._theme_color("frame_mid")
        frame_inner = self._theme_color("frame_inner")
        frame_shadow= self._theme_color("frame_shadow")

        # 面板矩形
        fl = self.board_offset_x - half
        ft = self.board_offset_y - half
        fw = gp + CELL_SIZE
        fh = gp + CELL_SIZE
        face_rect = pygame.Rect(fl, ft, fw, fh)

        # 边框矩形
        fr_l = fl - BOARD_BORDER
        fr_t = ft - BOARD_BORDER
        fr_w = fw + BOARD_BORDER*2
        fr_h = fh + BOARD_BORDER*2

        # 1) 投影阴影
        shadow = pygame.Rect(fr_l+4, fr_t+5, fr_w, fr_h)
        pygame.draw.rect(self.screen, frame_shadow, shadow, border_radius=10)

        # 2) 外框 深木色
        outer = pygame.Rect(fr_l, fr_t, fr_w, fr_h)
        pygame.draw.rect(self.screen, frame_outer, outer, border_radius=10)

        # 3) 中框
        mid = pygame.Rect(fr_l+4, fr_t+4, fr_w-8, fr_h-8)
        pygame.draw.rect(self.screen, frame_mid, mid, border_radius=6)

        # 4) 内框 浅木色
        inner = pygame.Rect(fr_l+6, fr_t+6, fr_w-10, fr_h-10)
        pygame.draw.rect(self.screen, frame_inner, inner, border_radius=4)

        # 5) 棋盘面板
        pygame.draw.rect(self.screen, board_face, face_rect)

        # 细木纹纹理（仅木纹主题）
        if self.theme == "wood":
            for i in range(1, BOARD_SIZE):
                yy = ft + i * CELL_SIZE
                grain = pygame.Surface((fw, 2), pygame.SRCALPHA)
                grain.fill((205, 180, 148, 38))
                self.screen.blit(grain, (fl, yy - 1))

        # 6) 网格线
        for i in range(BOARD_SIZE):
            sx = self.board_offset_x
            sy = self.board_offset_y + i*CELL_SIZE
            ex = self.board_offset_x + gp
            pygame.draw.line(self.screen, grid_line, (sx,sy),(ex,sy), 1)
            sx = self.board_offset_x + i*CELL_SIZE
            sy = self.board_offset_y
            ey = self.board_offset_y + gp
            pygame.draw.line(self.screen, grid_line, (sx,sy),(sx,ey), 1)

        # 7) 星位
        for r,c in [(3,3),(3,7),(3,11),(7,3),(7,7),(7,11),(11,3),(11,7),(11,11)]:
            cx = self.board_offset_x + c*CELL_SIZE
            cy = self.board_offset_y + r*CELL_SIZE
            pygame.draw.circle(self.screen, star_dot, (cx,cy), 4)

        # 8) 坐标
        cf = self.coord_font
        for c in range(BOARD_SIZE):
            lb = chr(ord('A')+c) if c<8 else chr(ord('A')+c+1)
            tx = cf.render(lb, True, coord_text)
            cx = self.board_offset_x + c*CELL_SIZE
            cy = ft - BOARD_BORDER + 3
            self.screen.blit(tx, (cx-tx.get_width()//2, cy))
        for r in range(BOARD_SIZE):
            tx = cf.render(str(r+1), True, coord_text)
            cx = fl - BOARD_BORDER + 3
            cy = self.board_offset_y + r*CELL_SIZE
            self.screen.blit(tx, (cx, cy-tx.get_height()//2))

    # ================================================================
    #  绘制 — 棋子（增强阴影 & 立体光泽）
    # ================================================================
    def _draw_pieces(self):
        """绘制所有棋子（带落子动画）"""
        # ── 更新动画帧 ──
        completed = []
        for anim in self.animations:
            anim['frame'] += 1
            if anim['frame'] >= ANIM_DURATION_FRAMES:
                completed.append(anim)
        for a in completed:
            self.animations.remove(a)

        # ── 获取动画中的格子集合 ──
        anim_cells = {(a['row'], a['col']) for a in self.animations}

        # ── 正常绘制 ──
        for r in range(BOARD_SIZE):
            for c in range(BOARD_SIZE):
                if self.board[r][c] and (r, c) not in anim_cells:
                    self._piece_shadow(r, c)
        for r in range(BOARD_SIZE):
            for c in range(BOARD_SIZE):
                if self.board[r][c] and (r, c) not in anim_cells:
                    self._piece_body(r, c, self.board[r][c])

        # ── 动画棋子 ──
        for anim in self.animations:
            r, c = anim['row'], anim['col']
            p = anim['player']
            progress = anim['frame'] / ANIM_DURATION_FRAMES    # 0→1
            self._piece_animated(r, c, p, progress)

    def _piece_shadow(self, row, col):
        """棋子底部投影 — 使用预渲染 Surface"""
        x = self.board_offset_x + col * CELL_SIZE
        y = self.board_offset_y + row * CELL_SIZE
        R  = CELL_SIZE // 2 - 2
        self.screen.blit(self._shadow_srf, (x - R - 4, y - R - 4))

    def _piece_body(self, row, col, player):
        """单颗棋子本体 — 多层渐变 + 高光 + 边缘暗线"""
        cx = self.board_offset_x + col*CELL_SIZE
        cy = self.board_offset_y + row*CELL_SIZE
        R  = CELL_SIZE//2 - 2

        if player == 1:   # 黑子
            layers = [
                ((18,18,18),     R),
                ((28,28,28),     R-1),
                ((44,44,44),     R-4),
                ((65,65,65),     R-8),
                ((100,100,100),  max(R-12,2)),
            ]
            edge = (8,8,8)
        else:             # 白子
            layers = [
                ((170,168,160),  R),
                ((195,193,185),  R-2),
                ((215,213,208),  R-4),
                ((232,230,226),  R-7),
                ((250,248,244),  max(R-11,2)),
            ]
            edge = (148,145,135)

        # 逐层绘制
        for clr, rr in layers:
            if rr<=0: continue
            pygame.draw.circle(self.screen, clr, (cx, cy), rr)
        # 边缘线
        pygame.draw.circle(self.screen, edge, (cx, cy), R, 1)

        # 左上角镜面高光（使用预渲染 Surface）
        hl_r  = max(R // 3, 3)
        hl_x  = cx - R // 3
        hl_y  = cy - R // 3
        hl_srf = self._hl_black_srf if player == 1 else self._hl_white_srf
        self.screen.blit(hl_srf, (hl_x - hl_r - 1, hl_y - hl_r - 1))

        # 右下角淡反光（使用预渲染 Surface）
        ref_r  = max(R // 4, 2)
        ref_x  = cx + R // 4
        ref_y  = cy + R // 4
        ref_srf = self._ref_black_srf if player == 1 else self._ref_white_srf
        self.screen.blit(ref_srf, (ref_x - ref_r - 1, ref_y - ref_r - 1))

    def _piece_animated(self, row, col, player, progress):
        """绘制动画中的棋子（缩放 + 淡入）"""
        cx = self.board_offset_x + col * CELL_SIZE
        cy = self.board_offset_y + row * CELL_SIZE
        R  = CELL_SIZE // 2 - 2

        # 缓动：先快后慢（ease-out）
        t = 1.0 - (1.0 - progress) ** 2.5
        scale = 0.3 + 0.7 * t
        alpha = int(255 * progress)
        current_r = int(R * scale)

        if current_r <= 0:
            return

        # 子 Surface 上绘制，然后缩放并带透明度 blit
        draw_r = R + 4
        piece_srf = pygame.Surface((draw_r * 2, draw_r * 2), pygame.SRCALPHA)

        if player == 1:
            layers = [
                ((18, 18, 18, alpha),    current_r),
                ((28, 28, 28, alpha),    max(current_r - 1, 0)),
                ((44, 44, 44, alpha),    max(current_r - 4, 0)),
                ((65, 65, 65, alpha),    max(current_r - 8, 0)),
                ((100, 100, 100, alpha), max(current_r - 12, 1)),
            ]
            edge = (8, 8, 8, alpha)
        else:
            layers = [
                ((170, 168, 160, alpha),  current_r),
                ((195, 193, 185, alpha),  max(current_r - 2, 0)),
                ((215, 213, 208, alpha),  max(current_r - 4, 0)),
                ((232, 230, 226, alpha),  max(current_r - 7, 0)),
                ((250, 248, 244, alpha),  max(current_r - 11, 1)),
            ]
            edge = (148, 145, 135, alpha)

        for clr, rr in layers:
            if rr <= 0:
                continue
            pygame.draw.circle(piece_srf, clr, (draw_r, draw_r), rr)
        if current_r > 0:
            pygame.draw.circle(piece_srf, edge, (draw_r, draw_r), current_r, 1)

        self.screen.blit(piece_srf, (cx - draw_r, cy - draw_r))

    # ================================================================
    #  绘制 — 胜利棋子高光（脉冲光晕 + 粒子特效）
    # ================================================================
    def _draw_win_highlight(self):
        """胜利后，在 5 颗获胜棋子上绘制脉冲光晕、金色描边、连接线与粒子特效"""
        if not self.game_over or self.winner is None or not self.win_positions:
            return

        t = (pygame.time.get_ticks() - self._ticks_start) / 1000.0
        pulse     = 0.5 + 0.5 * math.sin(t * 3.5)          # 0~1 呼吸
        pulse_fast = 0.5 + 0.5 * math.sin(t * 6.0)         # 快速脉冲

        # 赢家颜色方案
        if self.winner == 1:
            win_color  = (255, 218, 50)   # 暖金色（黑子赢）
            ring_color = (255, 200, 20)
        else:
            win_color  = (255, 255, 100)  # 亮金色（白子赢）
            ring_color = (255, 245, 80)

        px_coords = [(
            self.board_offset_x + col * CELL_SIZE,
            self.board_offset_y + row * CELL_SIZE
        ) for row, col in self.win_positions]

        # ── 五连连线（脉冲宽度的金色丝带）──
        line_alpha = int(80 + 60 * pulse)
        line_width = int(2 + 3 * pulse)
        if len(px_coords) >= 2:
            for i in range(len(px_coords) - 1):
                x1, y1 = px_coords[i]
                x2, y2 = px_coords[i + 1]
                # 中间发光层
                mid_srf = pygame.Surface((abs(x2-x1) + 12, abs(y2-y1) + 12), pygame.SRCALPHA)
                mid_srf.fill((0, 0, 0, 0))
                ox, oy = 6, 6
                pygame.draw.line(mid_srf, (*ring_color, line_alpha),
                                 (ox, oy), (ox + (x2-x1), oy + (y2-y1)), line_width)
                self.screen.blit(mid_srf, (min(x1,x2) - ox, min(y1,y2) - oy))

        glow_a = int(80 + 80 * pulse)
        ring_a = int(130 + 100 * pulse)

        for idx, (row, col) in enumerate(self.win_positions):
            cx = px_coords[idx][0]
            cy = px_coords[idx][1]
            R  = CELL_SIZE // 2 - 2

            # ── 外层光晕（大光圈）──
            outer_r = int(CELL_SIZE * 0.55 + 4 * pulse)
            glow_srf = pygame.Surface((outer_r * 2, outer_r * 2), pygame.SRCALPHA)
            for ring in range(3):
                rr = outer_r - ring * 3
                if rr < 2:
                    continue
                alpha = max(glow_a - ring * 22, 5)
                pygame.draw.circle(glow_srf, (*win_color, alpha), (outer_r, outer_r), rr)
            self.screen.blit(glow_srf, (cx - outer_r, cy - outer_r))

            # ── 棋子高亮描边（金色粗线覆盖棋子边缘）──
            border_r  = R + 2
            border_alpha = int(160 + 70 * pulse)
            border_srf = pygame.Surface((border_r * 2 + 4, border_r * 2 + 4), pygame.SRCALPHA)
            pygame.draw.circle(border_srf, (*ring_color, border_alpha),
                               (border_r + 2, border_r + 2), border_r, 3)
            self.screen.blit(border_srf, (cx - border_r - 2, cy - border_r - 2))

            # ── 脉冲光环（细线圆环）──
            ring_r = int(CELL_SIZE * 0.38 + 5 * pulse)
            ring_srf = pygame.Surface((ring_r * 2, ring_r * 2), pygame.SRCALPHA)
            pygame.draw.circle(ring_srf, (*ring_color, ring_a),
                               (ring_r, ring_r), ring_r, 2)
            self.screen.blit(ring_srf, (cx - ring_r, cy - ring_r))

            # ── 棋子表面染色覆盖（脉冲亮色）──
            tint_alpha = int(30 + 30 * pulse)
            tint_r = R - 1
            tint_srf = pygame.Surface((tint_r * 2, tint_r * 2), pygame.SRCALPHA)
            pygame.draw.circle(tint_srf, (*win_color, tint_alpha),
                               (tint_r, tint_r), tint_r)
            self.screen.blit(tint_srf, (cx - tint_r, cy - tint_r))

            # ── 旋转粒子（4 颗绕棋子旋转）──
            for p_idx, angle_offset in enumerate([0, math.pi/2, math.pi, math.pi*3/2]):
                angle = t * 2.5 + angle_offset
                dist  = int(CELL_SIZE * 0.38 + 3 * math.sin(t * 5.0 + p_idx))
                px = cx + int(dist * math.cos(angle))
                py = cy + int(dist * math.sin(angle))
                p_size = int(3 + 2 * pulse_fast)
                p_alpha = int(150 + 80 * pulse_fast)
                p_srf = pygame.Surface((p_size * 2, p_size * 2), pygame.SRCALPHA)
                pygame.draw.circle(p_srf, (*ring_color, p_alpha), (p_size, p_size), p_size)
                self.screen.blit(p_srf, (px - p_size, py - p_size))

    # ================================================================
    #  绘制 — 辅助元素
    # ================================================================
    def _last_move_indicator(self):
        if self.last_move is None: return
        r, c = self.last_move
        x = self.board_offset_x + c*CELL_SIZE
        y = self.board_offset_y + r*CELL_SIZE
        clr = COLOR_HIGHLIGHT if self.board[r][c]==1 else (78,78,218)
        pygame.draw.circle(self.screen, clr, (x,y), 5)

    def _hover_preview(self):
        if self.game_over: return
        cell = self.get_clicked_cell(self.mouse_x, self.mouse_y)
        if cell is None: return
        r, c = cell
        if self.board[r][c]!=0: return
        cx = self.board_offset_x + c*CELL_SIZE
        cy = self.board_offset_y + r*CELL_SIZE
        R  = CELL_SIZE//2 - 2

        if self.current_player==1:
            rgba = (50,50,50,80)
            edge_rgba = (80,80,80,150)
        else:
            rgba = (240,235,228,80)
            edge_rgba = (220,215,205,150)

        ghost_srf = pygame.Surface((R * 2 + 4, R * 2 + 4), pygame.SRCALPHA)
        pygame.draw.circle(ghost_srf, rgba, (R + 2, R + 2), R)
        pygame.draw.circle(ghost_srf, edge_rgba, (R + 2, R + 2), R, 1)
        self.screen.blit(ghost_srf, (cx - R - 2, cy - R - 2))

    # ================================================================
    #  绘制 — 胜利横幅（呼吸脉冲动画）
    # ================================================================
    def _victory_banner(self):
        if not self.game_over or self.winner is None: return

        # 时间驱动动画
        t   = (pygame.time.get_ticks() - self._ticks_start) / 1000.0
        pulse  = 0.5 + 0.5 * math.sin(t * 2.8)
        glow_a = int(20 + 35 * pulse)

        bw, bh = 440, 80
        bx = (WINDOW_WIDTH - bw)//2
        by = 4

        if self.winner==1:
            bg     = (44,36,28)
            fg     = (255,218,138)
            glow   = (185,142,58)
            txt    = "✧  黑 棋 胜 利  ✧"
        else:
            bg     = (62,56,48)
            fg     = (255,255,240)
            glow   = (222,218,200)
            txt    = "✧  白 棋 胜 利  ✧"

        # 外发光
        glow_srf = pygame.Surface((bw+16,bh+16), pygame.SRCALPHA)
        pygame.draw.rect(glow_srf, (*glow, glow_a),
                         (0,0,bw+16,bh+16), border_radius=16)
        self.screen.blit(glow_srf, (bx-8, by-6))

        # 横幅主体
        br = pygame.Rect(bx, by, bw, bh)
        pygame.draw.rect(self.screen, bg, br, border_radius=14)
        pygame.draw.rect(self.screen, glow, br, 2, border_radius=14)

        # 副光晕条
        hl_alpha = int(35 + 20*pulse)
        hl_srf = pygame.Surface((bw-20, 8), pygame.SRCALPHA)
        hl_srf.fill((255,255,255,hl_alpha))
        self.screen.blit(hl_srf, (bx+10, by+4))

        # 胜利文字
        txt_srf = self.big_font.render(txt, True, fg)
        self.screen.blit(
            txt_srf,
            (bx + (bw - txt_srf.get_width()) // 2,
             by + 8))

        # ── 对局时长称号 ──
        if self._game_title:
            title_srf = self.small_font.render(self._game_title, True, fg)
            self.screen.blit(title_srf,
                (bx + (bw - title_srf.get_width()) // 2,
                 by + bh - 28))

        # 闪烁粒子
        for side in (-1, 1):
            px = bx + bw//2 + side*int(90 + 25*math.sin(t*3.5+side))
            py = by + bh//2 + int(8*math.cos(t*4.2+side))
            p_a = int(140 + 80*math.sin(t*5.0+side))
            if p_a<0: p_a=0
            p_srf = pygame.Surface((8,8), pygame.SRCALPHA)
            pygame.draw.circle(p_srf, (*fg, p_a), (4,4), 3)
            self.screen.blit(p_srf, (px-4, py-4))

    # ================================================================
    #  绘制 — 按钮
    # ================================================================
    def _draw_btn(self, rect, text, col_n, col_h, txt_col, fnt):
        """通用圆角按钮，返回是否悬停"""
        hover = rect.collidepoint(self.mouse_x, self.mouse_y)
        bg  = col_h if hover else col_n
        bdr = tuple(min(c+25,255) for c in bg) if hover else tuple(max(c-35,0) for c in bg)

        pygame.draw.rect(self.screen, bg,  rect, border_radius=7)
        pygame.draw.rect(self.screen, bdr, rect, 2, border_radius=7)

        if hover:
            gr = rect.inflate(5,5)
            gs = pygame.Surface((gr.w,gr.h), pygame.SRCALPHA)
            pygame.draw.rect(gs, (*bdr,65), (0,0,gr.w,gr.h), border_radius=9)
            self.screen.blit(gs, (gr.x, gr.y))

        text_surf = fnt.render(text, True, txt_col)
        self.screen.blit(text_surf, (rect.x + (rect.w - text_surf.get_width()) // 2,
                                     rect.y + (rect.h - text_surf.get_height()) // 2))
        return hover

    # ================================================================
    #  绘制 — Toast
    # ================================================================
    def _draw_toast(self):
        if self.toast_timer<=0 or self.toast_message is None: return
        self.toast_timer -= 1
        if self.toast_timer<30:
            alpha = int(255*self.toast_timer/30)
        else:
            alpha = 220

        msg_surf = self.small_font.render(self.toast_message, True, (252, 248, 240))
        mw, mh = msg_surf.get_width(), msg_surf.get_height()
        pad = 12
        toast_srf = pygame.Surface((mw + pad * 2, mh + pad), pygame.SRCALPHA)
        pygame.draw.rect(toast_srf, (90, 60, 40, alpha),
                         (0, 0, mw + pad * 2, mh + pad), border_radius=7)
        toast_srf.blit(msg_surf, (pad, pad // 2))
        tx = (WINDOW_WIDTH - toast_srf.get_width()) // 2
        ty = WINDOW_HEIGHT - 62
        self.screen.blit(toast_srf, (tx, ty))
        if self.toast_timer<=0:
            self.toast_message = None

    # ================================================================
    #  绘制 — 开始界面菜单
    # ================================================================
    def _draw_menu(self):
        """绘制游戏开始菜单：大标题 + 双模式选择按钮"""
        self.buttons.clear()
        self.button_hover = None

        cx = WINDOW_WIDTH // 2
        cy = WINDOW_HEIGHT // 2

        # 半透明背景棋盘预览（朦胧的网格残影）
        board_preview = pygame.Surface((WINDOW_WIDTH, WINDOW_HEIGHT), pygame.SRCALPHA)
        self._draw_board_preview(board_preview)
        self.screen.blit(board_preview, (0, 0))

        # ── 深色半透明遮罩 ──
        mask = pygame.Surface((WINDOW_WIDTH, WINDOW_HEIGHT))
        mask.fill((0, 0, 0))
        mask.set_alpha(120)
        self.screen.blit(mask, (0, 0))

        # ── 主标题 ──
        t = (pygame.time.get_ticks() - self._ticks_start) / 1000.0
        title_text = self.mega_font.render(WINDOW_TITLE, True, (255, 245, 220))
        title_w, title_h = title_text.get_width(), title_text.get_height()

        # 标题呼吸效果
        title_scale = 1.0 + 0.02 * math.sin(t * 2.0)
        tw = int(title_w * title_scale)
        th = int(title_h * title_scale)
        title_scaled = pygame.transform.smoothscale(title_text, (max(tw, 1), max(th, 1)))
        title_x = cx - tw // 2
        title_y = cy - 110

        # 标题光晕
        glow_alpha = int(40 + 25 * math.sin(t * 2.8))
        glow_srf = pygame.Surface((tw + 40, th + 30), pygame.SRCALPHA)
        glow_srf.fill((200, 170, 120, glow_alpha))
        self.screen.blit(glow_srf, (title_x - 20, title_y - 15))

        self.screen.blit(title_scaled,
                         (cx - title_scaled.get_width() // 2,
                          title_y + (th - title_scaled.get_height()) // 2))

        # ── 副标题 ──
        subtitle = self.small_font.render("— 传统策略对弈 —", True, (200, 185, 150))
        self.screen.blit(subtitle, (cx - subtitle.get_width() // 2, title_y + th + 18))

        # ── 装饰分隔线 ──
        line_y = title_y + th + 48
        line_len = 220
        pygame.draw.line(self.screen, (180, 150, 100, 90),
                         (cx - line_len // 2, line_y),
                         (cx + line_len // 2, line_y), 2)

        # ── 模式选择按钮（大按钮）──
        btn_w, btn_h = 220, 56
        btn_gap = 26
        btn_y = line_y + 36

        btn_colors = {
            "pvp": {
                "normal":   (112, 142, 96),
                "hover":    (142, 170, 126),
                "border":   (148, 172, 130),
                "normal_t": (255, 255, 245),
                "hover_t":  (255, 255, 255),
            },
            "pve": {
                "normal":   (142, 120, 72),
                "hover":    (172, 148, 98),
                "border":   (190, 166, 116),
                "normal_t": (255, 250, 240),
                "hover_t":  (255, 255, 250),
            },
        }

        for idx, mode_key in enumerate(["pvp", "pve"]):
            rect = pygame.Rect(cx - btn_w // 2, btn_y + idx * (btn_h + btn_gap), btn_w, btn_h)
            key_name = f"menu_{mode_key}"
            self.buttons[key_name] = rect

            hover = rect.collidepoint(self.mouse_x, self.mouse_y)
            if hover:
                self.button_hover = key_name

            cs = btn_colors[mode_key]
            bg  = cs["hover"] if hover else cs["normal"]
            tc  = cs["hover_t"] if hover else cs["normal_t"]

            # 外发光
            if hover:
                glow_r = rect.inflate(12, 12)
                gs = pygame.Surface((glow_r.w, glow_r.h), pygame.SRCALPHA)
                pygame.draw.rect(gs, (*cs["border"], 70),
                                 (0, 0, glow_r.w, glow_r.h), border_radius=14)
                self.screen.blit(gs, (glow_r.x, glow_r.y))

            # 按钮主体
            pygame.draw.rect(self.screen, bg, rect, border_radius=12)
            pygame.draw.rect(self.screen, cs["border"], rect, 3, border_radius=12)

            # 顶部高光线
            hl_y = rect.y + 3
            hl_rect = pygame.Rect(rect.x + 12, hl_y, rect.w - 24, 4)
            hl_s = pygame.Surface((hl_rect.w, hl_rect.h), pygame.SRCALPHA)
            hl_s.fill((255, 255, 255, 55))
            self.screen.blit(hl_s, (hl_rect.x, hl_rect.y))

            # 按钮文字
            label = "双人对战" if mode_key == "pvp" else "人机对战"
            btn_txt = self.title_font.render(label, True, tc)
            self.screen.blit(btn_txt,
                (rect.x + (rect.w - btn_txt.get_width()) // 2,
                 rect.y + (rect.h - btn_txt.get_height()) // 2))

            # 小描述
            desc = "同机轮流落子" if mode_key == "pvp" else "与计算机对弈"
            desc_srf = self.tiny_font.render(desc, True, (190, 175, 145))
            self.screen.blit(desc_srf,
                (cx - desc_srf.get_width() // 2,
                 rect.y + rect.h + 4))

        # ── 难度选择（仅人机对战相关）──
        diff_labels = [("easy", "简单"), ("medium", "中等"), ("hard", "困难")]
        diff_btn_w = 68
        diff_btn_h = 30
        diff_gap   = 8
        diff_total_w = len(diff_labels) * diff_btn_w + (len(diff_labels) - 1) * diff_gap
        diff_start_x = cx - diff_total_w // 2
        diff_y = btn_y + 2 * (btn_h + btn_gap) + 14

        # ── 先后手选择（在模式按钮和难度之间）──
        first_y = btn_y + 2 * (btn_h + btn_gap) - 20
        first_hint = self.tiny_font.render("先后手", True, (165, 145, 110))
        self.screen.blit(first_hint, (cx - first_hint.get_width() // 2, first_y - 16))

        first_labels = [(1, "执黑先手"), (2, "执白后手"), (0, "随机分配")]
        f_btn_w = 78
        f_btn_h = 28
        f_gap   = 6
        f_total_w = len(first_labels) * f_btn_w + (len(first_labels) - 1) * f_gap
        f_start_x = cx - f_total_w // 2
        f_y = first_y

        f_col_map = {
            1: {"bg": (55, 55, 55),     "border": (120, 120, 120), "active_bg": (80, 80, 80)},
            2: {"bg": (195, 190, 180),  "border": (210, 205, 195), "active_bg": (220, 215, 208),
                "txt": (60, 55, 45),    "active_txt": (40, 35, 25)},
            0: {"bg": (92, 108, 132),   "border": (120, 138, 160), "active_bg": (120, 136, 158)},
        }

        for i, (f_val, f_label) in enumerate(first_labels):
            frx = f_start_x + i * (f_btn_w + f_gap)
            frect = pygame.Rect(frx, f_y, f_btn_w, f_btn_h)
            fkey = f"first_{f_val}"
            self.buttons[fkey] = frect

            active = (self.human_choice == f_val)
            hover  = frect.collidepoint(self.mouse_x, self.mouse_y)
            if hover:
                self.button_hover = fkey

            cs = f_col_map[f_val]
            is_dark = (f_val == 1)
            if active:
                bg_c   = cs["active_bg"]
                bdr_c  = cs["border"]
                txt_c  = cs.get("active_txt", (255, 255, 250))
            elif hover:
                bg_c   = tuple(min(c + 30, 255) for c in cs["bg"])
                bdr_c  = cs["border"]
                txt_c  = cs.get("txt", (255, 252, 240))
            else:
                bg_c   = cs["bg"]
                bdr_c  = cs["border"]
                txt_c  = cs.get("txt", (235, 225, 200))

            pygame.draw.rect(self.screen, bg_c,  frect, border_radius=6)
            pygame.draw.rect(self.screen, bdr_c, frect, 2, border_radius=6)
            if active:
                glow = frect.inflate(8, 8)
                gs = pygame.Surface((glow.w, glow.h), pygame.SRCALPHA)
                pygame.draw.rect(gs, (*bdr_c, 60), (0, 0, glow.w, glow.h), border_radius=10)
                self.screen.blit(gs, (glow.x, glow.y))
            ftxt = self.tiny_font.render(f_label, True, txt_c)
            self.screen.blit(ftxt,
                (frect.x + (frect.w - ftxt.get_width()) // 2,
                 frect.y + (frect.h - ftxt.get_height()) // 2 + 1))

        # 调整难度区域下移
        diff_y = f_y + f_btn_h + 22

        # 难度标签
        diff_hint = self.tiny_font.render("AI 难度", True, (165, 145, 110))
        self.screen.blit(diff_hint, (cx - diff_hint.get_width() // 2, diff_y - 16))

        diff_col_map = {
            "easy":   {"bg": (98, 156, 82),  "border": (128, 182, 112), "active_bg": (128, 188, 110)},
            "medium": {"bg": (168, 140, 52), "border": (198, 168, 78),   "active_bg": (210, 178, 80)},
            "hard":   {"bg": (168, 62, 52),  "border": (198, 90, 78),    "active_bg": (210, 88, 72)},
        }

        for i, (dk, dlabel) in enumerate(diff_labels):
            drx = diff_start_x + i * (diff_btn_w + diff_gap)
            drect = pygame.Rect(drx, diff_y, diff_btn_w, diff_btn_h)
            dkey = f"diff_{dk}"
            self.buttons[dkey] = drect

            active = (self.difficulty == dk)
            hover  = drect.collidepoint(self.mouse_x, self.mouse_y)
            if hover:
                self.button_hover = dkey

            cs = diff_col_map[dk]
            if active:
                bg_col   = cs["active_bg"]
                bdr_col  = cs["border"]
                txt_col  = (255, 255, 250)
                txt_font = self.small_font
            elif hover:
                bg_col   = tuple(min(c + 30, 255) for c in cs["bg"])
                bdr_col  = cs["border"]
                txt_col  = (255, 252, 240)
                txt_font = self.small_font
            else:
                bg_col   = cs["bg"]
                bdr_col  = cs["border"]
                txt_col  = (235, 225, 200)
                txt_font = self.small_font

            pygame.draw.rect(self.screen, bg_col,  drect, border_radius=6)
            pygame.draw.rect(self.screen, bdr_col, drect, 2, border_radius=6)

            # 活跃时加外光晕
            if active:
                glow = drect.inflate(8, 8)
                gs = pygame.Surface((glow.w, glow.h), pygame.SRCALPHA)
                pygame.draw.rect(gs, (*bdr_col, 60), (0, 0, glow.w, glow.h), border_radius=10)
                self.screen.blit(gs, (glow.x, glow.y))

            dtxt = txt_font.render(dlabel, True, txt_col)
            self.screen.blit(dtxt,
                (drect.x + (drect.w - dtxt.get_width()) // 2,
                 drect.y + (drect.h - dtxt.get_height()) // 2 + 1))

        # ── 底部版本信息 ──
        ver = self.micro_font.render("Pygame  |  15×15 标准棋盘", True, (150, 130, 100))
        self.screen.blit(ver, (cx - ver.get_width() // 2, WINDOW_HEIGHT - 36))

    def _draw_board_preview(self, surface):
        """在给定 Surface 上绘制淡色棋盘预览（用于菜单背景）"""
        half = CELL_SIZE // 2
        gp   = (BOARD_SIZE - 1) * CELL_SIZE
        fl   = self.board_offset_x - half
        ft   = self.board_offset_y - half
        fw   = gp + CELL_SIZE
        fh   = gp + CELL_SIZE

        board_face = self._theme_color("board_face")
        grid_line  = self._theme_color("grid_line")
        star_dot   = self._theme_color("star_dot")

        # 淡色面板
        face = pygame.Surface((fw, fh), pygame.SRCALPHA)
        face.fill((*board_face, 40))
        surface.blit(face, (fl, ft))

        # 网格线
        for i in range(BOARD_SIZE):
            x = self.board_offset_x
            y = self.board_offset_y + i * CELL_SIZE
            pygame.draw.line(surface, (*grid_line, 35),
                             (x, y), (x + gp, y), 1)
            x = self.board_offset_x + i * CELL_SIZE
            y = self.board_offset_y
            pygame.draw.line(surface, (*grid_line, 35),
                             (x, y), (x, y + gp), 1)

        # 星位
        for r, c in [(3,3),(3,7),(3,11),(7,3),(7,7),(7,11),(11,3),(11,7),(11,11)]:
            cx = self.board_offset_x + c * CELL_SIZE
            cy = self.board_offset_y + r * CELL_SIZE
            pygame.draw.circle(surface, (*star_dot, 50), (cx, cy), 4)

    # ================================================================
    #  绘制 — 右侧控制面板（对齐棋盘外框、优化布局）
    # ================================================================
    def _draw_info_panel(self):
        px = self._panel_x()
        pw = WINDOW_WIDTH - px - PANEL_RIGHT_MARGIN
        if pw < 140:
            return

        self.buttons.clear()
        self.button_hover = None

        # ── 主题颜色 ──
        panel_bg   = self._theme_color("panel_bg")
        panel_line = self._theme_color("panel_line")
        text_color = (130, 105, 78) if self.theme != "dark" else (180, 165, 140)
        stat_color = (125, 102, 76) if self.theme != "dark" else (175, 160, 140)

        # 计算棋盘外框的位置和尺寸（用于上下对齐）
        half = CELL_SIZE // 2
        gp   = (BOARD_SIZE - 1) * CELL_SIZE
        ft   = self.board_offset_y - half
        fw   = gp + CELL_SIZE
        frame_top = ft - BOARD_BORDER
        frame_h   = fw + BOARD_BORDER * 2

        # ── 面板背景（与棋盘外框上端对齐，下方扩展到窗口底部）──
        panel_y = frame_top
        panel_h = max(frame_h, WINDOW_HEIGHT - panel_y - PANEL_BOTTOM_MARGIN + 4)
        bg_pad = PANEL_H_PAD + 4
        bg_srf = pygame.Surface((pw + bg_pad * 2, panel_h), pygame.SRCALPHA)
        bg_srf.fill(panel_bg)
        pygame.draw.rect(bg_srf, (*panel_line, 80),
                         (0, 0, pw + bg_pad * 2, panel_h), 1, border_radius=8)
        self.screen.blit(bg_srf, (px - bg_pad, panel_y))

        # ── 内容区顶部起始 ──
        py = panel_y + PANEL_TOP_MARGIN

        # ══════════════════════════════════════════════
        #  ① 模式选择
        # ══════════════════════════════════════════════
        label = self.micro_font.render("— 模式选择 —", True, text_color)
        self.screen.blit(label, (px + (pw - label.get_width()) // 2, py - 8))
        py += MODE_LABEL_TOP

        side_pad = PANEL_H_PAD * 2
        btn_w    = (pw - side_pad - MODE_BTN_GAP) // 2
        btn_h    = MODE_BTN_HEIGHT
        left_x   = px + PANEL_H_PAD

        pvp_rect = pygame.Rect(left_x, py, btn_w, btn_h)
        pve_rect = pygame.Rect(left_x + btn_w + MODE_BTN_GAP, py, btn_w, btn_h)
        self.buttons["mode_pvp"] = pvp_rect
        self.buttons["mode_pve"] = pve_rect

        for mode_key, rect in [("pvp", pvp_rect), ("pve", pve_rect)]:
            active = (self.mode == mode_key)
            hover  = rect.collidepoint(self.mouse_x, self.mouse_y)
            if active:
                bg, bdr, txt_c = (155, 130, 100), (180, 152, 122), (255, 252, 245)
            elif hover:
                bg, bdr, txt_c = (195, 170, 140), (210, 188, 158), (70, 48, 28)
            else:
                bg, bdr, txt_c = (215, 195, 168), (190, 165, 138), (110, 88, 62)

            lbl = "双人对战" if mode_key == "pvp" else "人机对战"
            pygame.draw.rect(self.screen, bg,  rect, border_radius=6)
            pygame.draw.rect(self.screen, bdr, rect, 2,   border_radius=6)
            text_surf = self.tiny_font.render(lbl, True, txt_c)
            self.screen.blit(text_surf,
                (rect.x + (rect.w - text_surf.get_width()) // 2,
                 rect.y + (rect.h - text_surf.get_height()) // 2))

        py += btn_h + MODE_BELOW

        # ══════════════════════════════════════════════
        #  难度选择（仅人机对战模式）
        # ══════════════════════════════════════════════
        if self.mode == "pve":
            diff_label = self.micro_font.render("— AI 难度 —", True, text_color)
            self.screen.blit(diff_label, (px + (pw - diff_label.get_width()) // 2, py - 8))
            py += MODE_LABEL_TOP - 4

            diff_items = [("easy", "简单"), ("medium", "中等"), ("hard", "困难")]
            diff_btn_w = (pw - side_pad - MODE_BTN_GAP * 2) // 3
            diff_btn_h = 26
            diff_col_map = {
                "easy":   {"bg": (98, 156, 82),  "border": (128, 182, 112)},
                "medium": {"bg": (168, 140, 52), "border": (198, 168, 78)},
                "hard":   {"bg": (168, 62, 52),  "border": (198, 90, 78)},
            }
            for i, (dk, dlabel) in enumerate(diff_items):
                drx = left_x + i * (diff_btn_w + MODE_BTN_GAP)
                drect = pygame.Rect(drx, py, diff_btn_w, diff_btn_h)
                dkey = f"diff_{dk}"
                self.buttons[dkey] = drect

                active = (self.difficulty == dk)
                hover  = drect.collidepoint(self.mouse_x, self.mouse_y)
                if hover:
                    self.button_hover = dkey

                cs = diff_col_map[dk]
                if active:
                    bg_c, bd_c, t_c = cs["active_bg"] if "active_bg" in cs else tuple(
                        min(v + 25, 255) for v in cs["bg"]), cs["border"], (255, 255, 250)
                elif hover:
                    bg_c, bd_c, t_c = tuple(min(v + 30, 255) for v in cs["bg"]), cs["border"], (255, 252, 240)
                else:
                    bg_c, bd_c, t_c = cs["bg"], cs["border"], (220, 210, 185)

                if active:
                    bg_c = tuple(min(v + 30, 255) for v in cs["bg"])

                pygame.draw.rect(self.screen, bg_c,  drect, border_radius=5)
                pygame.draw.rect(self.screen, bd_c, drect, 2,    border_radius=5)
                dtxt = self.tiny_font.render(dlabel, True, t_c)
                self.screen.blit(dtxt,
                    (drect.x + (drect.w - dtxt.get_width()) // 2,
                     drect.y + (drect.h - dtxt.get_height()) // 2 + 1))

            py += diff_btn_h + MODE_BELOW

            # ── 先后手选择 ──
            first_label = self.micro_font.render("— 先后手 —", True, text_color)
            self.screen.blit(first_label, (px + (pw - first_label.get_width()) // 2, py - 8))
            py += MODE_LABEL_TOP - 4

            first_items = [(1, "执黑"), (2, "执白"), (0, "随机")]
            f_btn_w = (pw - side_pad - MODE_BTN_GAP * 2) // 3
            f_btn_h = 26
            f_col_map = {
                1: {"bg": (55, 55, 55),     "border": (120, 120, 120)},
                2: {"bg": (195, 190, 180),  "border": (210, 205, 195)},
                0: {"bg": (92, 108, 132),   "border": (120, 138, 160)},
            }
            for i, (f_val, f_label) in enumerate(first_items):
                frx = left_x + i * (f_btn_w + MODE_BTN_GAP)
                frect = pygame.Rect(frx, py, f_btn_w, f_btn_h)
                fkey = f"first_{f_val}"
                self.buttons[fkey] = frect

                active = (self.human_choice == f_val)
                hover  = frect.collidepoint(self.mouse_x, self.mouse_y)
                if hover:
                    self.button_hover = fkey

                cs = f_col_map[f_val]
                if active:
                    bg_c = cs.get("active_bg", tuple(min(v + 30, 255) for v in cs["bg"]))
                    bd_c, t_c = cs["border"], (255, 255, 250)
                elif hover:
                    bg_c = tuple(min(v + 30, 255) for v in cs["bg"])
                    bd_c, t_c = cs["border"], (255, 252, 240)
                else:
                    bg_c, bd_c = cs["bg"], cs["border"]
                    t_c = (60, 55, 45) if f_val == 2 else (220, 210, 185)

                pygame.draw.rect(self.screen, bg_c,  frect, border_radius=5)
                pygame.draw.rect(self.screen, bd_c, frect, 2,    border_radius=5)
                ftxt = self.tiny_font.render(f_label, True, t_c)
                self.screen.blit(ftxt,
                    (frect.x + (frect.w - ftxt.get_width()) // 2,
                     frect.y + (frect.h - ftxt.get_height()) // 2 + 1))

            py += f_btn_h + MODE_BELOW

        # ══════════════════════════════════════════════
        #  分隔线 1
        # ══════════════════════════════════════════════
        sep_l = px + SEP_MARGIN
        sep_r = px + pw - SEP_MARGIN
        pygame.draw.line(self.screen, panel_line, (sep_l, py), (sep_r, py), 1)
        py += SEP_BELOW

        # ══════════════════════════════════════════════
        #  ② 当前回合 / 胜负
        # ══════════════════════════════════════════════
        if self.mode == "pve":
            role_text = "你执黑" if self.human_player == 1 else "你执白"
            role_srf = self.micro_font.render(role_text, True, text_color)
            self.screen.blit(role_srf, (px + (pw - role_srf.get_width()) // 2, py - 8))
            py += MODE_LABEL_TOP - 4

        if self.game_over:
            if self.winner is not None:
                turn_label = "黑棋胜利！" if self.winner == 1 else "白棋胜利！"
                turn_color = (175, 48, 28) if self.winner == 1 else (38, 78, 138)
                dot_color  = (50, 50, 50)   if self.winner == 1 else (230, 225, 215)
            else:
                turn_label, turn_color, dot_color = "平局", (100, 100, 100), (175, 170, 160)
        else:
            turn_label = "黑棋回合" if self.current_player == 1 else "白棋回合"
            turn_color = (62, 44, 28) if self.theme != "dark" else (220, 200, 170)
            dot_color  = COLOR_BLACK if self.current_player == 1 else COLOR_WHITE

        turn_surf = self.font.render(turn_label, True, turn_color)
        turn_h    = turn_surf.get_height()

        dot_r   = DOT_RADIUS
        row_h   = max(turn_h, dot_r * 2)
        row_mid = py + row_h // 2

        dot_cx = px + DOT_LEFT
        dot_cy = row_mid
        pygame.draw.circle(self.screen, dot_color, (dot_cx, dot_cy), dot_r)
        if self.current_player == 2 and not self.game_over:
            pygame.draw.circle(self.screen, (168, 162, 150), (dot_cx, dot_cy), dot_r, 1)

        text_x = dot_cx + dot_r + DOT_TEXT_GAP
        text_y = row_mid - turn_h // 2
        self.screen.blit(turn_surf, (text_x, text_y))

        py += row_h + TURN_BELOW

        # ══════════════════════════════════════════════
        #  ③ 步数统计
        # ══════════════════════════════════════════════
        total_moves = len(self.move_history)
        black_count = sum(1 for _, _, p in self.move_history if p == 1)
        white_count = sum(1 for _, _, p in self.move_history if p == 2)
        stat_text   = f"黑{black_count} · 白{white_count} · 共{total_moves}手"
        stat_surf   = self.micro_font.render(stat_text, True, stat_color)
        self.screen.blit(stat_surf, (px + STAT_LEFT, py))
        py += STAT_BELOW

        # ══════════════════════════════════════════════
        #  ④ 计时器
        # ══════════════════════════════════════════════
        if self.time_control > 0:
            timer_label = self.micro_font.render("— 棋 钟 —", True, text_color)
            self.screen.blit(timer_label, (px + (pw - timer_label.get_width()) // 2, py))
            py += 14

            for p_idx, (p_color, p_name, p_time) in enumerate([
                (COLOR_BLACK, "黑", self.black_time_ms),
                (COLOR_WHITE, "白", self.white_time_ms),
            ]):
                time_str = self._format_time(p_time)
                # 当前玩家时间高亮
                if not self.game_over and self.current_player == (p_idx + 1):
                    t_clr = (210, 50, 30) if p_time < 30000 else (50, 50, 50)
                else:
                    t_clr = (100, 100, 100) if self.theme != "dark" else (160, 160, 160)

                # 小棋子指示
                dot_r2 = 5
                dot_cx2 = px + STAT_LEFT + dot_r2
                dot_cy2 = py + self.micro_font.get_height() // 2
                pygame.draw.circle(self.screen, p_color, (dot_cx2, dot_cy2), dot_r2)
                if p_idx == 1:
                    pygame.draw.circle(self.screen, (150, 145, 135), (dot_cx2, dot_cy2), dot_r2, 1)

                time_srf = self.small_font.render(f"{p_name} {time_str}", True, t_clr)
                self.screen.blit(time_srf, (dot_cx2 + dot_r2 + 6, py))
                py += 20

        # ══════════════════════════════════════════════
        #  分隔线 2
        # ══════════════════════════════════════════════
        pygame.draw.line(self.screen, panel_line, (sep_l, py), (sep_r, py), 1)
        py += SEP_BELOW

        # ══════════════════════════════════════════════
        #  ⑤ AI 思考中
        # ══════════════════════════════════════════════
        ai_section_h = 0
        if self.mode == "pve" and self.current_player == self.ai_player and not self.game_over:
            t2   = (pygame.time.get_ticks() - self._ticks_start) // 400
            dots = "." * ((t2 % 3) + 1)
            th   = self.small_font.render(f"AI 思考中{dots}", True, (130, 98, 62))
            self.screen.blit(th, (px + (pw - th.get_width()) // 2, py))
            ai_section_h = AI_SECTION_H
            py += ai_section_h

        # ══════════════════════════════════════════════
        #  ⑥ 主题 / 时间设置行
        # ══════════════════════════════════════════════
        set_btn_w = (pw - side_pad - 6) // 2
        set_btn_h = 24

        # ── 主题切换按钮 ──
        theme_labels = {"wood": "木纹", "elegant": "素雅", "dark": "深色"}
        next_themes = {"wood": "elegant", "elegant": "dark", "dark": "wood"}
        theme_rect = pygame.Rect(left_x, py, set_btn_w, set_btn_h)
        self.buttons["theme_toggle"] = theme_rect
        hover_t = theme_rect.collidepoint(self.mouse_x, self.mouse_y)
        bg_tt = (140, 160, 175) if hover_t else (110, 130, 150)
        pygame.draw.rect(self.screen, bg_tt, theme_rect, border_radius=4)
        theme_srf = self.tiny_font.render(f"主题:{theme_labels[self.theme]}", True, (255, 255, 245))
        self.screen.blit(theme_srf, (theme_rect.x + (theme_rect.w - theme_srf.get_width()) // 2,
                                      theme_rect.y + (theme_rect.h - theme_srf.get_height()) // 2))

        # ── 时间控制按钮 ──
        time_rect = pygame.Rect(left_x + set_btn_w + 6, py, set_btn_w, set_btn_h)
        self.buttons["time_toggle"] = time_rect
        hover_tm = time_rect.collidepoint(self.mouse_x, self.mouse_y)
        bg_tm = (170, 140, 90) if hover_tm else (140, 110, 65)
        pygame.draw.rect(self.screen, bg_tm, time_rect, border_radius=4)
        tc_label = TIME_LABELS.get(self.time_control, "5 分钟")
        time_srf = self.tiny_font.render(f"ʘ{tc_label}", True, (255, 255, 245))
        self.screen.blit(time_srf, (time_rect.x + (time_rect.w - time_srf.get_width()) // 2,
                                     time_rect.y + (time_rect.h - time_srf.get_height()) // 2))

        py += set_btn_h + 10

        # ══════════════════════════════════════════════
        #  ⑦ 功能按钮（自动贴底分布）
        # ══════════════════════════════════════════════
        btn_w    = pw - FUNC_BTN_H_PAD * 2
        btn_h    = FUNC_BTN_HEIGHT
        btn_x    = px + FUNC_BTN_H_PAD

        btn_defs = [
            ("再来一局", "restart",
             (112, 132, 96),  (144, 162, 126), (255, 255, 245)),
            ("悔   棋", "undo",
             (162, 126, 68),  (192, 154, 90),  (255, 250, 240)),
            ("退出游戏", "exit",
             (156, 86, 76),   (186, 110, 98),  (255, 245, 240)),
        ]

        btn_total_h = len(btn_defs) * btn_h + (len(btn_defs) - 1) * FUNC_BTN_GAP

        panel_bottom = panel_y + panel_h - PANEL_BOTTOM_MARGIN
        btn_start_y  = panel_bottom - btn_total_h

        # 如果内容已经超过按钮起始位置，则紧接内容
        if py > btn_start_y:
            btn_start_y = py + PANEL_H_PAD + 10

        py = btn_start_y
        for txt, key, nc, hc, txc in btn_defs:
            rect = pygame.Rect(btn_x, py, btn_w, btn_h)
            self.buttons[key] = rect
            if self._draw_btn(rect, txt, nc, hc, txc, self.small_font):
                self.button_hover = key
            py += btn_h + FUNC_BTN_GAP

    # ================================================================
    #  总绘制
    # ================================================================
    def draw(self):
        self.screen.fill(self._theme_color("bg"))

        if self.game_state == "menu":
            self._draw_menu()
        else:
            self._draw_board()
            self._draw_pieces()
            self._draw_win_highlight()
            self._last_move_indicator()
            self._hover_preview()
            self._draw_info_panel()
            self._victory_banner()

        self._draw_toast()
        pygame.display.flip()

    # ================================================================
    #  事件处理
    # ================================================================
    def handle_events(self):
        self.mouse_x, self.mouse_y = pygame.mouse.get_pos()
        for ev in pygame.event.get():
            if ev.type == pygame.QUIT:
                return False
            if ev.type == pygame.KEYDOWN:
                if ev.key == pygame.K_ESCAPE:
                    if self.game_state == "menu":
                        return False
                    # 游戏中按 ESC 返回菜单
                    self.game_state = "menu"
                    self.reset_game()
                    return True
                elif ev.key == pygame.K_r and self.game_state != "menu":
                    self.reset_game()
                elif ev.key == pygame.K_u and self.game_state != "menu":
                    self.undo_move()

            if ev.type == pygame.MOUSEBUTTONDOWN and ev.button == 1:
                mx, my = self.mouse_x, self.mouse_y

                # ═══ 菜单状态 ═══
                if self.game_state == "menu":
                    for key in ("menu_pvp", "menu_pve"):
                        if key in self.buttons and self.buttons[key].collidepoint(mx, my):
                            self.mode = "pvp" if key == "menu_pvp" else "pve"
                            self.game_state = "playing"
                            self.reset_game()
                            diff_name = {"easy": "简单", "medium": "中等", "hard": "困难"}[self.difficulty]
                            if self.mode == "pve":
                                side_name = {1: "执黑", 2: "执白"}.get(self.human_player, "随机")
                                self._toast(f"人机对战 · {side_name} · {diff_name}")
                            else:
                                self._toast("双人对战模式")
                            return True
                    # 先后手切换按钮（菜单）
                    for f_val in (1, 2, 0):
                        fkey = f"first_{f_val}"
                        if fkey in self.buttons and self.buttons[fkey].collidepoint(mx, my):
                            self.human_choice = f_val
                            name = {1: "执黑先手", 2: "执白后手", 0: "随机分配"}[f_val]
                            self._toast(f"先后手：{name}")
                            return True
                    # 难度切换按钮（菜单）
                    for dk in ("easy", "medium", "hard"):
                        dkey = f"diff_{dk}"
                        if dkey in self.buttons and self.buttons[dkey].collidepoint(mx, my):
                            self.difficulty = dk
                            diff_name = {"easy": "简单", "medium": "中等", "hard": "困难"}[dk]
                            self._toast(f"AI 难度：{diff_name}")
                            return True
                    return True

                # ═══ 游戏中 ═══
                handled = False
                for key in ("mode_pvp", "mode_pve", "restart", "undo", "exit",
                            "diff_easy", "diff_medium", "diff_hard",
                            "first_1", "first_2", "first_0",
                            "theme_toggle", "time_toggle"):
                    if key in self.buttons and self.buttons[key].collidepoint(mx, my):
                        if key == "restart":
                            self.reset_game()
                            handled = True
                        elif key == "undo":
                            self.undo_move()
                            handled = True
                        elif key == "exit":
                            self.game_state = "menu"
                            self.reset_game()
                            handled = True
                        elif key == "mode_pvp" and self.mode != "pvp":
                            self.mode = "pvp"
                            self.reset_game()
                            self._toast("双人对战")
                            handled = True
                        elif key == "mode_pve" and self.mode != "pve":
                            self.mode = "pve"
                            self.reset_game()
                            diff_name = {"easy": "简单", "medium": "中等", "hard": "困难"}
                            side_name = {1: "执黑", 2: "执白"}.get(self.human_player, "随机")
                            self._toast(f"人机对战 · {side_name} · {diff_name[self.difficulty]}")
                            handled = True
                        elif key == "diff_easy":
                            self.difficulty = "easy"
                            self._toast("AI 难度：简单")
                            handled = True
                        elif key == "diff_medium":
                            self.difficulty = "medium"
                            self._toast("AI 难度：中等")
                            handled = True
                        elif key == "diff_hard":
                            self.difficulty = "hard"
                            self._toast("AI 难度：困难")
                            handled = True
                        elif key == "first_1":
                            self.human_choice = 1
                            self._toast("先后手：执黑先手（重新开局生效）")
                            handled = True
                        elif key == "first_2":
                            self.human_choice = 2
                            self._toast("先后手：执白后手（重新开局生效）")
                            handled = True
                        elif key == "first_0":
                            self.human_choice = 0
                            self._toast("先后手：随机分配（重新开局生效）")
                            handled = True
                        elif key == "theme_toggle":
                            next_t = {"wood": "elegant", "elegant": "dark", "dark": "wood"}
                            t_name = {"wood": "木纹", "elegant": "素雅", "dark": "深色"}
                            self.theme = next_t[self.theme]
                            self._toast(f"主题切换：{t_name[self.theme]}")
                            handled = True
                        elif key == "time_toggle":
                            cur_idx = TIME_OPTIONS.index(self.time_control) if self.time_control in TIME_OPTIONS else -1
                            next_idx = (cur_idx + 1) % len(TIME_OPTIONS)
                            self.time_control = TIME_OPTIONS[next_idx]
                            self._toast(f"限时：{TIME_LABELS[self.time_control]}（重新开局生效）")
                            handled = True
                        break

                # 棋盘落子
                if not handled and not self.game_over:
                    ok = (self.mode == "pvp") or \
                         (self.mode == "pve" and self.current_player == self.human_player)
                    if ok:
                        cell = self.get_clicked_cell(mx, my)
                        if cell:
                            self.place_piece(*cell)
                            if (self.mode == "pve" and not self.game_over
                                    and self.current_player == self.ai_player):
                                self.ai_delay = 22
        return True

    # ================================================================
    #  主循环
    # ================================================================
    def run(self):
        running = True
        while running:
            running = self.handle_events()
            if self.game_state == "playing":
                self._update_timer()
            self.draw()
            if (self.mode=="pve" and not self.game_over
                    and self.current_player==self.ai_player and self.ai_delay>0):
                self.ai_delay -= 1
                if self.ai_delay==0:
                    self._ai_play()
            self.clock.tick(60)
        pygame.quit()
        sys.exit()


# ==================== 入口 ====================
if __name__ == "__main__":
    game = GomokuGame()
    game.run()



















#机械臂人脸追踪
导入包
import cv2 as cv
import threading
from time import sleep
import ipywidgets as widgets
from IPython.display import display
import Arm_Lib
初始化机械臂位置
Arm = Arm_Lib.Arm_Device()
joints_0 = [90, 135, 20, 25, 90, 30]
Arm.Arm_serial_servo_write6_array(joints_0, 1500)
定义位置式PID控制器
class PositionalPID:
    def __init__(self, P, I, D):
        self.Kp = P # 比例系数
        self.Ki = I # 积分系数
        self.Kd = D # 微分系数
        self.SystemOutput = 0.0  # 初始化系统的输出值
        self.ResultValueBack = 0.0 # 初始化上次系统的输出值
        self.PidOutput = 0.0 # 初始化PID控制器的输出值
        self.PIDErrADD = 0.0 # 初始化PID误差累加值
        self.ErrBack = 0.0 # 初始化上次的误差值
    # 设置PID控制器参数
    def SetStepSignal(self, StepSignal):
        Err = StepSignal - self.SystemOutput  # 计算当前偏差
        KpWork = self.Kp * Err  # 计算比例项
        KiWork = self.Ki * self.PIDErrADD  # 计算积分项
        KdWork = self.Kd * (Err - self.ErrBack) # 计算微分项
        self.PidOutput = KpWork + KiWork + KdWork # 计算PID输出
        self.PIDErrADD += Err # 更新PID误差累加值
        self.ErrBack = Err # 更新上次的误差值
    # 设置一阶惯性环节系统  其中InertiaTime为惯性时间常数, SampleTime为采样时间
    def SetInertiaTime(self, InertiaTime, SampleTime):
        # 根据惯性时间常数和PID输出计算当前系统输出
        self.SystemOutput = (InertiaTime * self.ResultValueBack + \
                             SampleTime * self.PidOutput) / (SampleTime + InertiaTime)
        # 更新上次系统的输出值
        self.ResultValueBack = self.SystemOutput
 定义人脸追踪方法
class face_follow:
    def __init__(self):
        self.Arm = Arm_Lib.Arm_Device()
        self.target_servox=90  # 机械臂1号舵机的初始角度
        self.target_servoy=45  # 用于3号和4号舵机的角度控制
        self.xservo_pid = PositionalPID(0.5, 0.2, 0.35) 
        self.yservo_pid = PositionalPID(0.5, 0.2, 0.35)
        # 创建opencv的联级分类器的实例
        self.faceDetect = cv.CascadeClassifier("haarcascade_frontalface_default.xml")

    # 对人脸进行过滤
    def face_filter(self, faces):
        if len(faces) == 0: return None
        # 找画面中面积最大的人脸
        max_face = max(faces, key=lambda face: face[2] * face[3])
        (x, y, w, h) = max_face
        # 设置人脸检测最小阈值
        if w < 10 or h < 10: return None
        return max_face
    
    # 人脸追踪
    def follow_function(self, img):
        # 统一输入图像的大小
        img = cv.resize(img, (640, 480))
        # 复制原始图像,避免处理过程中干扰
        img = img.copy()
        # 图像灰度处理
        gray = cv.cvtColor(img, cv.COLOR_BGR2GRAY)
        # 检测人脸
        faces = self.faceDetect.detectMultiScale(gray, scaleFactor=1.3, minNeighbors=5)
        if len(faces) != 0:
            face = self.face_filter(faces) # 过滤人脸，返回面积最大的人脸
            (x, y, w, h) = face
            # 在原彩图上绘制矩形和标签
            cv.rectangle(img, (x, y), (x + w, y + h), (0, 255, 0), 4)
            cv.putText(img, 'Person', (280, 30), cv.FONT_HERSHEY_SIMPLEX, 0.8, (105, 105, 105), 2)
            # 计算框中心点的坐标
            point_x = x + w / 2
            point_y = y + h / 2
            
            #  如果1号舵机的角度不大于180且检测框中心的x坐标大于320，或者1号舵机的角度值不小于0且检测框中心的x坐标小于320，则进行PID控制
            if not (self.target_servox>=180 and point_x<=320 or self.target_servox<=0 and point_x>=320):
                self.xservo_pid.SystemOutput = point_x  # 将检测框中心的x坐标作为PID的初始系统输出
                self.xservo_pid.SetStepSignal(320) # 设置舵机在x轴方向上的目标位置为320，更新PID控制器参数
                self.xservo_pid.SetInertiaTime(0.01, 0.1) # 设置PID的惯性时间
                # 更新1号舵机的角度值
                target_valuex = int(1500 + self.xservo_pid.SystemOutput)
                self.target_servox = int((target_valuex - 500) / 10)
                # 设置移动限制
                if self.target_servox > 180:self.target_servox = 180
                if self.target_servox < 0: self.target_servox = 0
             #  如果1号舵机的角度不大于180且检测框中心的y坐标大于240，或者1号舵机的角度值不小于0且检测框中心的y坐标小于240，则进行PID控制       
            if not (self.target_servoy>=180 and point_y<=240 or self.target_servoy<=0 and point_y>=240):
                # 输入Y轴方向参数PID控制输入
                self.yservo_pid.SystemOutput = point_y
                self.yservo_pid.SetStepSignal(240)
                self.yservo_pid.SetInertiaTime(0.01, 0.1)
                target_valuey = int(1500 + self.yservo_pid.SystemOutput)
                self.target_servoy = int((target_valuey - 500) / 10) - 45
                # 设置移动限制
                if self.target_servoy > 360: self.target_servoy = 360
                if self.target_servoy < 0: self.target_servoy = 0
            # 调整机械臂各个舵机的旋转角度
            joints_0 = [self.target_servox, 135, self.target_servoy / 2, self.target_servoy / 2, 90, 30]
            self.Arm.Arm_serial_servo_write6_array(joints_0, 300)
        return img
follow = face_follow()
创建控件
# 退出控件
# 指定“Exit”按钮的尺寸和对齐方式
button_layout = widgets.Layout(width='250px', height='50px', align_self='center')
output = widgets.Output()

exit_button = widgets.Button(description='Exit', button_style='danger', layout=button_layout)
# 图像控件
imgbox = widgets.Image(format='jpg', height=480, width=640, layout=widgets.Layout(align_self='center'))
# 空间布局
controls_box = widgets.VBox([imgbox, exit_button], layout=widgets.Layout(align_self='center'))
# 初始化模式
model = 'General'
def exit_button_Callback(value):
    global model
    model = 'Exit'
exit_button.on_click(exit_button_Callback)
 实现人脸追踪
def camera():
    global model
    # 打开摄像头
    capture = cv.VideoCapture(0)
    # 当摄像头正常打开的情况下循环执行
    while capture.isOpened():
        try:
            # 读取相机的每一帧
            _, img = capture.read()
            # 统一图像大小
            img = cv.resize(img, (640, 480))
            img = follow.follow_function(img)
            if model == 'Exit':
                cv.destroyAllWindows()
                capture.release()
                break
            imgbox.value = cv.imencode('.jpg', img)[1].tobytes()
        except KeyboardInterrupt:capture.release()
display(controls_box,output)
threading.Thread(target=camera, ).start()
