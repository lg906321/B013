<template>
    <view class="container">
        <view class="word-card" @tap="showDefinition">
            <view class="progress">
                <text>{{ currentIndex + 1 }} / {{ wordList.length }}</text>
            </view>
            <view class="word-content">
                <text class="word">{{ currentWord.word }}</text>
                <text class="phonetic" v-if="currentWord.phonetic">{{ currentWord.phonetic }}</text>
                <view class="definition-box" v-if="showDef">
                    <text class="definition">{{ currentWord.definition }}</text>
                </view>
                <view class="hint-box" v-else>
                    <text class="hint">点击卡片查看释义</text>
                </view>
            </view>
        </view>
        
        <view class="btn-group">
            <button class="btn btn-prev" @tap="prevWord" :disabled="currentIndex === 0">上一个</button>
            <button class="btn btn-next" @tap="nextWord" :disabled="currentIndex === wordList.length - 1">下一个</button>
        </view>
    </view>
</template>

<script>
export default {
    data() {
        return {
            currentIndex: 0,
            showDef: false,
            wordList: [
                {
                    word: 'abandon',
                    phonetic: '/əˈbændən/',
                    definition: 'v. 放弃；抛弃；遗弃'
                },
                {
                    word: 'ability',
                    phonetic: '/əˈbɪləti/',
                    definition: 'n. 能力；才能；本领'
                },
                {
                    word: 'absolute',
                    phonetic: '/ˈæbsəluːt/',
                    definition: 'adj. 绝对的；完全的；专制的'
                },
                {
                    word: 'absorb',
                    phonetic: '/əbˈzɔːrb/',
                    definition: 'v. 吸收；理解；使全神贯注'
                },
                {
                    word: 'abstract',
                    phonetic: '/ˈæbstrækt/',
                    definition: 'adj. 抽象的；n. 摘要；v. 提取'
                },
                {
                    word: 'academic',
                    phonetic: '/ˌækəˈdemɪk/',
                    definition: 'adj. 学术的；学院的；n. 大学教师'
                },
                {
                    word: 'accelerate',
                    phonetic: '/əkˈseləreɪt/',
                    definition: 'v. 加速；促进；加快'
                },
                {
                    word: 'access',
                    phonetic: '/ˈækses/',
                    definition: 'n. 通道；进入；v. 访问；存取'
                },
                {
                    word: 'accommodate',
                    phonetic: '/əˈkɒmədeɪt/',
                    definition: 'v. 容纳；适应；调解'
                },
                {
                    word: 'accompany',
                    phonetic: '/əˈkʌmpəni/',
                    definition: 'v. 陪伴；伴随；伴奏'
                }
            ]
        }
    },
    computed: {
        currentWord() {
            return this.wordList[this.currentIndex] || { word: '', phonetic: '', definition: '' }
        }
    },
    methods: {
        showDefinition() {
            this.showDef = true
        },
        prevWord() {
            if (this.currentIndex > 0) {
                this.currentIndex--
                this.showDef = false
            }
        },
        nextWord() {
            if (this.currentIndex < this.wordList.length - 1) {
                this.currentIndex++
                this.showDef = false
            }
        }
    }
}
</script>

<style>
.container {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 40rpx;
    min-height: 100vh;
    box-sizing: border-box;
}

.word-card {
    width: 100%;
    max-width: 600rpx;
    background-color: #ffffff;
    border-radius: 20rpx;
    padding: 40rpx;
    margin-bottom: 60rpx;
    box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.08);
    box-sizing: border-box;
}

.progress {
    text-align: center;
    margin-bottom: 30rpx;
}

.progress text {
    font-size: 28rpx;
    color: #999;
}

.word-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    min-height: 300rpx;
    justify-content: center;
}

.word {
    font-size: 64rpx;
    font-weight: bold;
    color: #333;
    margin-bottom: 20rpx;
}

.phonetic {
    font-size: 32rpx;
    color: #666;
    margin-bottom: 40rpx;
}

.definition-box {
    background-color: #f5f5f5;
    border-radius: 12rpx;
    padding: 30rpx;
    width: 100%;
    box-sizing: border-box;
}

.definition {
    font-size: 32rpx;
    color: #333;
    line-height: 1.6;
    text-align: center;
}

.hint-box {
    padding: 30rpx;
}

.hint {
    font-size: 28rpx;
    color: #aaa;
}

.btn-group {
    display: flex;
    justify-content: space-between;
    width: 100%;
    max-width: 600rpx;
    gap: 20rpx;
}

.btn {
    flex: 1;
    height: 100rpx;
    line-height: 100rpx;
    font-size: 32rpx;
    border-radius: 12rpx;
    border: none;
}

.btn-prev {
    background-color: #e0e0e0;
    color: #666;
}

.btn-next {
    background-color: #007aff;
    color: #fff;
}

.btn[disabled] {
    opacity: 0.5;
}
</style>
