<template>
  <div class="sales-dashboard-container">
    <vab-page-header 
      description="销售团队客户营收关系仪表盘，展示客户价值、团队业绩、行业分布等关键指标" 
      :icon="['fas', 'chart-line']" 
      title="销售仪表盘" 
    />
    
    <!-- 筛选面板 -->
    <el-card class="filter-card" shadow="never">
      <el-form :inline="true">
        <el-row :gutter="20">
          <el-col :md="6" :sm="12" :xs="24">
            <el-form-item label="时间段">
              <el-date-picker
                v-model="dateRange"
                type="daterange"
                range-separator="至"
                start-placeholder="开始日期"
                end-placeholder="结束日期"
                size="small"
                @change="handleDateChange"
              />
            </el-form-item>
          </el-col>
          <el-col :md="6" :sm="12" :xs="24">
            <el-form-item label="销售人员">
              <el-select 
                v-model="selectedSalesperson" 
                placeholder="选择销售人员" 
                clearable 
                size="small"
                @change="handleSalespersonChange"
              >
                <el-option label="全部" value="" />
                <el-option 
                  v-for="person in salespersons" 
                  :key="person.id" 
                  :label="person.name" 
                  :value="person.id" 
                />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :md="6" :sm="12" :xs="24">
            <el-form-item label="客户行业">
              <el-select 
                v-model="selectedIndustry" 
                placeholder="选择行业" 
                clearable 
                size="small"
                @change="handleIndustryChange"
              >
                <el-option label="全部" value="" />
                <el-option 
                  v-for="industry in industries" 
                  :key="industry" 
                  :label="industry" 
                  :value="industry" 
                />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :md="6" :sm="12" :xs="24">
            <el-form-item>
              <el-button 
                type="primary" 
                size="small" 
                icon="el-icon-refresh-left"
                @click="resetFilters"
              >
                重置筛选
              </el-button>
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
    </el-card>

    <!-- 图表展示区域 -->
    <div class="charts-container">
      <!-- 第一行：客户价值分布 + 销售团队业绩对比 -->
      <el-row :gutter="20" class="chart-row">
        <el-col :lg="12" :md="24" :sm="24" :xs="24">
          <el-card class="chart-card" shadow="hover">
            <div slot="header" class="card-header">
              <span class="card-title">客户价值分布</span>
              <small class="card-subtitle">展示客户数量、价值和销售额的关系</small>
            </div>
            <div ref="bubbleChart" class="chart-wrapper"></div>
          </el-card>
        </el-col>
        <el-col :lg="12" :md="24" :sm="24" :xs="24">
          <el-card class="chart-card" shadow="hover">
            <div slot="header" class="card-header">
              <span class="card-title">销售团队业绩对比</span>
              <small class="card-subtitle">各销售人员的业绩表现</small>
            </div>
            <div ref="barChart" class="chart-wrapper"></div>
          </el-card>
        </el-col>
      </el-row>

      <!-- 第二行：客户行业分布 + 营收时间趋势 -->
      <el-row :gutter="20" class="chart-row">
        <el-col :lg="12" :md="24" :sm="24" :xs="24">
          <el-card class="chart-card" shadow="hover">
            <div slot="header" class="card-header">
              <span class="card-title">客户行业分布</span>
              <small class="card-subtitle">不同行业客户的分布情况</small>
            </div>
            <div ref="pieChart" class="chart-wrapper"></div>
          </el-card>
        </el-col>
        <el-col :lg="12" :md="24" :sm="24" :xs="24">
          <el-card class="chart-card" shadow="hover">
            <div slot="header" class="card-header">
              <span class="card-title">营收时间趋势</span>
              <small class="card-subtitle">营收随时间的变化趋势</small>
            </div>
            <div ref="lineChart" class="chart-wrapper"></div>
          </el-card>
        </el-col>
      </el-row>

      <!-- 第三行：销售-客户关系桑基图 -->
      <el-row :gutter="20" class="chart-row">
        <el-col :span="24">
          <el-card class="chart-card" shadow="hover">
            <div slot="header" class="card-header">
              <span class="card-title">销售-客户关系</span>
              <small class="card-subtitle">销售人员与客户的对应关系</small>
            </div>
            <div ref="sankeyChart" class="chart-wrapper sankey-wrapper"></div>
          </el-card>
        </el-col>
      </el-row>
    </div>
  </div>
</template>

<script>
  import VabPageHeader from '@/components/VabPageHeader'
  import * as echarts from 'echarts'

  export default {
    name: 'SalesDashboard',
    components: {
      VabPageHeader,
    },
    data() {
      return {
        // 筛选条件
        dateRange: [],
        selectedSalesperson: '',
        selectedIndustry: '',
        
        // 图表实例
        bubbleChart: null,
        barChart: null,
        pieChart: null,
        lineChart: null,
        sankeyChart: null,
        
        // 基础数据
        salespersons: [
          { id: 'zhang', name: '张三' },
          { id: 'li', name: '李四' },
          { id: 'wang', name: '王五' },
          { id: 'zhao', name: '赵六' },
          { id: 'chen', name: '陈七' },
        ],
        industries: ['制造业', '金融业', '科技业', '零售业', '房地产', '医疗健康', '教育培训'],
        
        // 模拟数据
        rawData: [],
      }
    },
    mounted() {
      this.initData()
      this.initCharts()
      this.setupEventListeners()
    },
    beforeDestroy() {
      this.disposeCharts()
      window.removeEventListener('resize', this.resizeCharts)
    },
    methods: {
      // 初始化模拟数据
      initData() {
        // 生成模拟的销售数据
        this.rawData = this.generateMockData()
      },
      
      // 生成模拟数据
      generateMockData() {
        const data = []
        const customers = [
          '阿里巴巴', '腾讯', '百度', '华为', '小米', 
          '京东', '美团', '滴滴', '字节跳动', '拼多多',
          '招商银行', '工商银行', '平安保险', '中国移动', '中国石化',
          '万科', '恒大', '碧桂园', '海底捞', '三只松鼠'
        ]
        
        customers.forEach((customer, index) => {
          const salesperson = this.salespersons[Math.floor(Math.random() * this.salespersons.length)]
          const industry = this.industries[Math.floor(Math.random() * this.industries.length)]
          const revenue = Math.random() * 1000000 + 100000 // 10万到110万
          const customerValue = Math.random() * 1000 + 100 // 100到1100的客户价值评分
          const customerCount = Math.floor(Math.random() * 50) + 1 // 1到50个客户
          
          // 生成6个月的月度数据
          const monthlyData = []
          for (let i = 0; i < 6; i++) {
            const date = new Date()
            date.setMonth(date.getMonth() - (5 - i))
            monthlyData.push({
              date: date,
              revenue: revenue * (0.8 + Math.random() * 0.4), // 波动范围80%-120%
            })
          }
          
          data.push({
            id: index,
            customer: customer,
            salesperson: salesperson,
            industry: industry,
            revenue: revenue,
            customerValue: customerValue,
            customerCount: customerCount,
            monthlyData: monthlyData,
          })
        })
        
        return data
      },
      
      // 初始化所有图表
      initCharts() {
        this.initBubbleChart()
        this.initBarChart()
        this.initPieChart()
        this.initLineChart()
        this.initSankeyChart()
      },
      
      // 客户价值分布气泡图
      initBubbleChart() {
        this.bubbleChart = echarts.init(this.$refs.bubbleChart)
        
        const data = this.getFilteredData().map(item => [
          item.customerCount, // x轴：客户数量
          item.customerValue, // y轴：客户价值
          item.revenue / 10000, // 气泡大小：销售额（万元）
          item.customer, // 客户名称
          item.salesperson.name // 销售人员
        ])
        
        this.bubbleChart.setOption({
          title: {
            text: '客户价值分布',
            left: 'center',
            textStyle: { fontSize: 16 }
          },
          tooltip: {
            trigger: 'item',
            formatter: function(params) {
              const data = params.data
              return `客户：${data[3]}<br/>
                      销售：${data[4]}<br/>
                      客户数量：${data[0]}<br/>
                      客户价值：${data[1].toFixed(0)}<br/>
                      销售额：${data[2].toFixed(1)}万元`
            }
          },
          xAxis: {
            name: '客户数量',
            nameLocation: 'middle',
            nameGap: 30,
            type: 'value'
          },
          yAxis: {
            name: '客户价值评分',
            nameLocation: 'middle',
            nameGap: 50,
            type: 'value'
          },
          series: [{
            name: '客户分布',
            type: 'scatter',
            symbolSize: function(data) {
              return Math.sqrt(data[2]) * 2 // 根据销售额调整气泡大小
            },
            data: data,
            itemStyle: {
              color: function() {
                return '#' + Math.floor(Math.random()*16777215).toString(16)
              },
              opacity: 0.7
            },
            emphasis: {
              itemStyle: {
                opacity: 1
              }
            }
          }]
        })
      },
      
      // 销售团队业绩对比柱状图
      initBarChart() {
        this.barChart = echarts.init(this.$refs.barChart)
        
        const salesData = {}
        this.getFilteredData().forEach(item => {
          const name = item.salesperson.name
          if (!salesData[name]) {
            salesData[name] = 0
          }
          salesData[name] += item.revenue
        })
        
        const names = Object.keys(salesData)
        const values = names.map(name => salesData[name] / 10000) // 转换为万元
        
        this.barChart.setOption({
          title: {
            text: '销售业绩对比',
            left: 'center',
            textStyle: { fontSize: 16 }
          },
          tooltip: {
            trigger: 'axis',
            formatter: function(params) {
              return `${params[0].name}<br/>业绩：${params[0].value.toFixed(1)}万元`
            }
          },
          xAxis: {
            type: 'category',
            data: names,
            axisTick: {
              alignWithLabel: true
            }
          },
          yAxis: {
            type: 'value',
            name: '业绩（万元）',
            nameLocation: 'middle',
            nameGap: 40
          },
          series: [{
            name: '销售业绩',
            type: 'bar',
            data: values,
            itemStyle: {
              color: new echarts.graphic.LinearGradient(
                0, 0, 0, 1,
                [
                  {offset: 0, color: '#409EFF'},
                  {offset: 1, color: '#67C23A'}
                ]
              )
            },
            emphasis: {
              itemStyle: {
                color: new echarts.graphic.LinearGradient(
                  0, 0, 0, 1,
                  [
                    {offset: 0, color: '#67C23A'},
                    {offset: 1, color: '#409EFF'}
                  ]
                )
              }
            }
          }]
        })
      },
      
      // 客户行业分布饼图
      initPieChart() {
        this.pieChart = echarts.init(this.$refs.pieChart)
        
        const industryData = {}
        this.getFilteredData().forEach(item => {
          if (!industryData[item.industry]) {
            industryData[item.industry] = 0
          }
          industryData[item.industry] += 1
        })
        
        const pieData = Object.keys(industryData).map(industry => ({
          name: industry,
          value: industryData[industry]
        }))
        
        this.pieChart.setOption({
          title: {
            text: '行业分布',
            left: 'center',
            textStyle: { fontSize: 16 }
          },
          tooltip: {
            trigger: 'item',
            formatter: function(params) {
              return `${params.name}<br/>客户数：${params.value}<br/>占比：${params.percent}%`
            }
          },
          legend: {
            orient: 'vertical',
            left: 'left',
            data: pieData.map(item => item.name)
          },
          series: [{
            name: '行业分布',
            type: 'pie',
            radius: '60%',
            center: ['60%', '50%'],
            data: pieData,
            emphasis: {
              itemStyle: {
                shadowBlur: 10,
                shadowOffsetX: 0,
                shadowColor: 'rgba(0, 0, 0, 0.5)'
              }
            },
            labelLine: {
              show: true
            }
          }]
        })
      },
      
      // 营收时间趋势折线图
      initLineChart() {
        this.lineChart = echarts.init(this.$refs.lineChart)
        
        // 按月汇总数据
        const monthlyRevenue = {}
        this.getFilteredData().forEach(item => {
          item.monthlyData.forEach(monthData => {
            const monthKey = monthData.date.toISOString().substring(0, 7)
            if (!monthlyRevenue[monthKey]) {
              monthlyRevenue[monthKey] = 0
            }
            monthlyRevenue[monthKey] += monthData.revenue
          })
        })
        
        const months = Object.keys(monthlyRevenue).sort()
        const revenues = months.map(month => monthlyRevenue[month] / 10000)
        
        this.lineChart.setOption({
          title: {
            text: '营收趋势',
            left: 'center',
            textStyle: { fontSize: 16 }
          },
          tooltip: {
            trigger: 'axis',
            formatter: function(params) {
              return `${params[0].name}<br/>营收：${params[0].value.toFixed(1)}万元`
            }
          },
          xAxis: {
            type: 'category',
            data: months.map(month => {
              const date = new Date(month + '-01')
              return (date.getMonth() + 1) + '月'
            }),
            boundaryGap: false
          },
          yAxis: {
            type: 'value',
            name: '营收（万元）',
            nameLocation: 'middle',
            nameGap: 40
          },
          series: [{
            name: '月度营收',
            type: 'line',
            data: revenues,
            smooth: true,
            itemStyle: {
              color: '#E6A23C'
            },
            areaStyle: {
              color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
                { offset: 0, color: 'rgba(230, 162, 60, 0.3)' },
                { offset: 1, color: 'rgba(230, 162, 60, 0.1)' }
              ])
            }
          }]
        })
      },
      
      // 销售-客户关系桑基图
      initSankeyChart() {
        this.sankeyChart = echarts.init(this.$refs.sankeyChart)
        
        const nodes = []
        const links = []
        
        // 添加销售人员节点
        this.salespersons.forEach(person => {
          nodes.push({ name: person.name })
        })
        
        // 添加客户节点和链接
        this.getFilteredData().forEach(item => {
          nodes.push({ name: item.customer })
          links.push({
            source: item.salesperson.name,
            target: item.customer,
            value: Math.round(item.revenue / 10000) // 转换为万元并取整
          })
        })
        
        this.sankeyChart.setOption({
          title: {
            text: '销售-客户关系',
            left: 'center',
            textStyle: { fontSize: 16 }
          },
          tooltip: {
            trigger: 'item',
            triggerOn: 'mousemove',
            formatter: function(params) {
              if (params.dataType === 'edge') {
                return `${params.data.source} → ${params.data.target}<br/>业绩：${params.data.value}万元`
              } else {
                return params.name
              }
            }
          },
          series: [{
            type: 'sankey',
            data: nodes,
            links: links,
            nodeWidth: 30,
            nodeGap: 8,
            itemStyle: {
              borderWidth: 1,
              borderColor: '#aaa'
            },
            lineStyle: {
              color: 'source',
              curveness: 0.5
            },
            emphasis: {
              focus: 'adjacency'
            }
          }]
        })
      },
      
      // 获取筛选后的数据
      getFilteredData() {
        let filteredData = [...this.rawData]
        
        // 按销售人员筛选
        if (this.selectedSalesperson) {
          filteredData = filteredData.filter(item => 
            item.salesperson.id === this.selectedSalesperson
          )
        }
        
        // 按行业筛选
        if (this.selectedIndustry) {
          filteredData = filteredData.filter(item => 
            item.industry === this.selectedIndustry
          )
        }
        
        // 按时间段筛选（这里简化处理，实际应用中需要更复杂的逻辑）
        if (this.dateRange && this.dateRange.length === 2) {
          // 简化：如果有时间筛选，保留所有数据但可以在后续处理中使用
        }
        
        return filteredData
      },
      
      // 更新所有图表
      updateCharts() {
        this.initBubbleChart()
        this.initBarChart()
        this.initPieChart()
        this.initLineChart()
        this.initSankeyChart()
      },
      
      // 筛选条件变化处理
      handleDateChange() {
        this.updateCharts()
      },
      
      handleSalespersonChange() {
        this.updateCharts()
      },
      
      handleIndustryChange() {
        this.updateCharts()
      },
      
      // 重置筛选条件
      resetFilters() {
        this.dateRange = []
        this.selectedSalesperson = ''
        this.selectedIndustry = ''
        this.updateCharts()
      },
      
      // 设置事件监听
      setupEventListeners() {
        window.addEventListener('resize', this.resizeCharts)
      },
      
      // 图表自适应
      resizeCharts() {
        if (this.bubbleChart) this.bubbleChart.resize()
        if (this.barChart) this.barChart.resize()
        if (this.pieChart) this.pieChart.resize()
        if (this.lineChart) this.lineChart.resize()
        if (this.sankeyChart) this.sankeyChart.resize()
      },
      
      // 销毁图表实例
      disposeCharts() {
        if (this.bubbleChart) this.bubbleChart.dispose()
        if (this.barChart) this.barChart.dispose()
        if (this.pieChart) this.pieChart.dispose()
        if (this.lineChart) this.lineChart.dispose()
        if (this.sankeyChart) this.sankeyChart.dispose()
      }
    }
  }
</script>

<style lang="scss" scoped>
  .sales-dashboard-container {
    padding: 15px;
    background: $base-color-white;
    
    .filter-card {
      margin-bottom: 20px;
      
      .el-form-item {
        margin-bottom: 10px;
      }
    }
    
    .charts-container {
      .chart-row {
        margin-bottom: 20px;
        
        &:last-child {
          margin-bottom: 0;
        }
      }
      
      .chart-card {
        height: 100%;
        
        .card-header {
          .card-title {
            font-size: 16px;
            font-weight: 600;
            color: #303133;
          }
          
          .card-subtitle {
            display: block;
            font-size: 12px;
            color: #909399;
            margin-top: 4px;
          }
        }
        
        .chart-wrapper {
          width: 100%;
          height: 400px;
          
          &.sankey-wrapper {
            height: 500px;
          }
        }
      }
    }
  }
  
  // 响应式设计
  @media (max-width: 768px) {
    .sales-dashboard-container {
      padding: 10px;
      
      .filter-card {
        .el-col {
          margin-bottom: 10px;
        }
      }
      
      .charts-container {
        .chart-card {
          .chart-wrapper {
            height: 300px;
            
            &.sankey-wrapper {
              height: 400px;
            }
          }
        }
      }
    }
  }
  
  @media (max-width: 480px) {
    .sales-dashboard-container {
      .charts-container {
        .chart-card {
          .chart-wrapper {
            height: 250px;
            
            &.sankey-wrapper {
              height: 300px;
            }
          }
        }
      }
    }
  }
</style>