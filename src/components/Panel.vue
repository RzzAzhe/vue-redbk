<template>
    <div class="panel">
        <!-- 主菜单视图 -->
        <div v-show="!showCreatorCenter" class="main-menu">
            <div class="header">
                <img src="../assets/wm.png" alt="watermelon">
                <div>用户名 {{user.name}}</div>
            </div>
            <div class="content">
                <div class="con_item" @click="toggleCreatorCenter">
                    <div class="img">
                        <img src="../assets/icon9.png" alt="creator">
                    </div>
                    <div class="text">
                        <span>创作者中心</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon1.png" alt="look">
                    </div>
                    <div class="text">
                        <span>我的关注</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon2.png" alt="">
                    </div>
                    <div class="text">
                        <span>我的收藏</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon3.png" alt="">
                    </div>
                    <div class="text">
                        <span>消息</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon4.png" alt="">
                    </div>
                    <div class="text">
                        <span>购物车</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon5.png" alt="">
                    </div>
                    <div class="text">
                        <span>订单</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon6.png" alt="">
                    </div>
                    <div class="text">
                        <span>薯券</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon7.png" alt="">
                    </div>
                    <div class="text">
                        <span>心愿单</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon8.png" alt="">
                    </div>
                    <div class="text">
                        <span>黑卡会员</span>
                    </div>
                </div>
                <div class="con_item">
                    <div class="img">
                        <img src="../assets/icon9.png" alt="">
                    </div>
                    <div class="text">
                        <span>设置</span>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- 创作者中心视图 -->
        <div v-show="showCreatorCenter" class="creator-center">
            <div class="creator-header">
                <div class="back-btn" @click="toggleCreatorCenter">
                    <span>&larr;</span> 返回
                </div>
                <div class="creator-title">创作者中心</div>
            </div>
            <div class="creator-content">
                <!-- 创作者数据概览 -->
                <div class="creator-stats">
                    <div class="stat-title">数据概览</div>
                    <div class="stats-grid">
                        <div class="stat-item">
                            <div class="stat-value">{{ creatorData.fans }}</div>
                            <div class="stat-label">粉丝数</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-value">{{ creatorData.likes }}</div>
                            <div class="stat-label">获赞数</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-value">{{ creatorData.notes }}</div>
                            <div class="stat-label">笔记数</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-value">{{ creatorData.views }}</div>
                            <div class="stat-label">浏览量</div>
                        </div>
                    </div>
                </div>
                
                <!-- 创作者功能入口 -->
                <div class="creator-features">
                    <div class="features-title">创作者功能</div>
                    <div class="features-grid">
                        <div class="feature-item" @click="handleFeatureClick('publish')">
                            <div class="feature-icon">
                                <img src="../assets/icon3.png" alt="publish">
                            </div>
                            <div class="feature-name">发布笔记</div>
                        </div>
                        <div class="feature-item" @click="handleFeatureClick('manage')">
                            <div class="feature-icon">
                                <img src="../assets/icon2.png" alt="manage">
                            </div>
                            <div class="feature-name">作品管理</div>
                        </div>
                        <div class="feature-item" @click="handleFeatureClick('data')">
                            <div class="feature-icon">
                                <img src="../assets/icon1.png" alt="data">
                            </div>
                            <div class="feature-name">数据分析</div>
                        </div>
                        <div class="feature-item" @click="handleFeatureClick('income')">
                            <div class="feature-icon">
                                <img src="../assets/icon5.png" alt="income">
                            </div>
                            <div class="feature-name">收益中心</div>
                        </div>
                        <div class="feature-item" @click="handleFeatureClick('fans')">
                            <div class="feature-icon">
                                <img src="../assets/icon6.png" alt="fans">
                            </div>
                            <div class="feature-name">粉丝管理</div>
                        </div>
                        <div class="feature-item" @click="handleFeatureClick('tools')">
                            <div class="feature-icon">
                                <img src="../assets/icon7.png" alt="tools">
                            </div>
                            <div class="feature-name">创作工具</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
<script>
export default {
    data() {
        return {
            user: [],
            showCreatorCenter: false,
            creatorData: {
                fans: '12.5k',
                likes: '89.2k',
                notes: 45,
                views: '1.2M'
            }
        }
    },
    methods: {
        toggleCreatorCenter() {
            this.showCreatorCenter = !this.showCreatorCenter;
        },
        handleFeatureClick(feature) {
            console.log('点击了创作者功能:', feature);
            // 这里可以添加具体的功能逻辑
        }
    }
}
</script>
<style lang="stylus" rel="stylesheet/stylus" scoped>
.panel
    width 100%
    height 100%
    background white
    font-size 16px
    color #333
    
    .main-menu
        width 100%
        height 100%
        
    .header
        width 100%
        height 12%
        font-size 20px
        margin-top 40px
        text-align center
        display flex
        align-items center
        justify-content center
        flex-direction column
        img 
            width 50px
            height 50px
            margin-bottom 10px
        div
            font-size 18px
            color #333
            font-weight 500
            
    .content
        width 85%
        padding 20px 30px
        margin 0 auto
        overflow-y auto
        max-height 80%
        
        .con_item
            height 40px
            line-height 40px
            font-size 16px
            margin-bottom 15px
            padding 8px 12px
            border-radius 8px
            display flex
            flex-direction row
            align-items center
            cursor pointer
            transition background-color 0.2s ease
            
            &:hover
                background-color #f5f8fa
                
            .img 
                margin-right 15px
                display flex
                align-items center
                img
                    width 22px
                    height 22px
            .text 
                height 40px
                line-height 40px
                color #333
                font-size 15px
                
    .creator-center
        width 100%
        height 100%
        display flex
        flex-direction column
        
    .creator-header
        width 100%
        height 70px
        background #fff
        border-bottom 1px solid #e6e6e6
        display flex
        align-items center
        padding 0 20px
        box-sizing border-box
        position relative
        
        .back-btn
            position absolute
            left 20px
            display flex
            align-items center
            color #ff2741
            font-size 15px
            cursor pointer
            transition opacity 0.2s ease
            
            &:hover
                opacity 0.8
                
            span
                margin-right 5px
                font-size 18px
                
        .creator-title
            width 100%
            text-align center
            font-size 18px
            font-weight 600
            color #333
            
    .creator-content
        flex 1
        overflow-y auto
        padding 20px
        box-sizing border-box
        background #f5f8fa
        
    .creator-stats
        background #fff
        border-radius 12px
        padding 20px
        margin-bottom 20px
        box-shadow 0 2px 8px rgba(0, 0, 0, 0.05)
        
        .stat-title
            font-size 16px
            font-weight 600
            color #333
            margin-bottom 15px
            
        .stats-grid
            display grid
            grid-template-columns repeat(2, 1fr)
            gap 20px
            
            .stat-item
                text-align center
                padding 15px
                background #f5f8fa
                border-radius 8px
                
                .stat-value
                    font-size 24px
                    font-weight 700
                    color #ff2741
                    margin-bottom 5px
                    
                .stat-label
                    font-size 14px
                    color #666
                    
    .creator-features
        background #fff
        border-radius 12px
        padding 20px
        box-shadow 0 2px 8px rgba(0, 0, 0, 0.05)
        
        .features-title
            font-size 16px
            font-weight 600
            color #333
            margin-bottom 15px
            
        .features-grid
            display grid
            grid-template-columns repeat(3, 1fr)
            gap 15px
            
            .feature-item
                display flex
                flex-direction column
                align-items center
                padding 20px 10px
                background #f5f8fa
                border-radius 8px
                cursor pointer
                transition all 0.2s ease
                
                &:hover
                    background #e8f0f7
                    transform translateY(-2px)
                    box-shadow 0 4px 12px rgba(0, 0, 0, 0.1)
                    
                .feature-icon
                    width 40px
                    height 40px
                    margin-bottom 10px
                    display flex
                    align-items center
                    justify-content center
                    
                    img
                        width 28px
                        height 28px
                        
                .feature-name
                    font-size 14px
                    color #333
                    font-weight 500
</style>

