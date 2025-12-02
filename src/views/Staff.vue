<template>
  <div class="page-container">
    <div class="page-header">
      <div class="tab-nav">
        <div 
          class="tab-item" 
          :class="{ active: activeTab === 'staff' }"
          @click="switchTab('staff')"
        >
          员工审核
        </div>
        <div 
          class="tab-item" 
          :class="{ active: activeTab === 'invite' }"
          @click="switchTab('invite')"
        >
          邀请员工审核
        </div>
      </div>
    </div>

    <!-- 员工管理内容 -->
    <div v-if="activeTab === 'staff'" class="tab-content">
      <el-card>
        <template #header>
          <div style="width: 100%;">
            <!-- 筛选条件 -->
            <div style="display: flex; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 15px;">
              <div style="display: flex; align-items: center; gap: 5px;">
                <span style="font-size: 14px; color: #606266; white-space: nowrap;">员工姓名</span>
                <el-input
                  v-model="staffNameFilter"
                  placeholder="请输入员工姓名"
                  style="width: 150px;"
                  clearable
                />
              </div>
              
              <div style="display: flex; align-items: center; gap: 5px;">
                <span style="font-size: 14px; color: #606266; white-space: nowrap;">手机号码</span>
                <el-input
                  v-model="phoneFilter"
                  placeholder="请输入手机号码"
                  style="width: 150px;"
                  clearable
                />
              </div>
              
              <div style="display: flex; align-items: center; gap: 5px;">
                <span style="font-size: 14px; color: #606266; white-space: nowrap;">工号</span>
                <el-input
                  v-model="staffIdFilter"
                  placeholder="请输入工号"
                  style="width: 150px;"
                  clearable
                />
              </div>
              
              <div style="display: flex; align-items: center; gap: 5px;">
                <span style="font-size: 14px; color: #606266; white-space: nowrap;">状态</span>
                <el-select v-model="statusFilter" placeholder="请选择状态" style="width: 120px;">
                  <el-option label="全部" value="" />
                  <el-option label="启用" value="启用" />
                  <el-option label="过期" value="过期" />
                  <el-option label="禁用" value="禁用" />
                </el-select>
              </div>
              
              <div style="display: flex; align-items: center; gap: 5px;">
                <span style="font-size: 14px; color: #606266; white-space: nowrap;">创建来源</span>
                <el-select v-model="createSourceFilter" placeholder="请选择来源" style="width: 120px;">
                  <el-option label="全部" value="" />
                  <el-option label="门店" value="门店" />
                  <el-option label="集团" value="集团" />
                </el-select>
              </div>
              
              <div style="display: flex; align-items: center; gap: 5px;">
                <span style="font-size: 14px; color: #606266; white-space: nowrap;">所属职位</span>
                <el-select v-model="positionFilter" placeholder="请选择职位" style="width: 120px;">
                  <el-option label="全部" value="" />
                  <el-option label="管理员" value="管理员" />
                  <el-option label="门店店长" value="门店店长" />
                  <el-option label="收银员" value="收银员" />
                </el-select>
              </div>

              <el-button type="primary" @click="handleSearch">
                <el-icon><Search /></el-icon>
                搜索
              </el-button>
              

            </div>
            
            <!-- 操作按钮 -->
            <div style="display: flex; align-items: center; gap: 10px;">
              <el-button type="primary" @click="handleAdd">
                <el-icon><Plus /></el-icon>
                添加员工
              </el-button>
              
              <el-button 
                type="warning" 
                @click="handleBatchExtend"
                :disabled="selectedRows.length === 0"
              >
                <el-icon><Clock /></el-icon>
                批量延期
              </el-button>
              
              <el-button 
                type="success" 
                @click="handleChangeSuperAdmin"
                style="border: 2px solid red !important;"
              >
                <el-icon><User /></el-icon>
                变更超级管理员
              </el-button>
            </div>
          </div>
        </template>
        
        <el-table 
          :data="staff" 
          style="width: 100%"
          @selection-change="handleSelectionChange"
          :row-class-name="tableRowClassName"
          v-loading="tableLoading"
        >
          <el-table-column type="selection" width="55" />
          <el-table-column prop="staffId" label="工号" min-width="100" show-overflow-tooltip />
          <el-table-column prop="name" label="员工姓名" min-width="120" show-overflow-tooltip />
          <el-table-column prop="phone" label="手机号" min-width="130" show-overflow-tooltip />
          <el-table-column prop="position" label="所属职位" min-width="120">
            <template #default="{ row }">
              <el-tag :type="getPositionType(row.position)" size="small">{{ row.position }}</el-tag>
            </template>
          </el-table-column>
          <el-table-column prop="department" label="部门" min-width="120" show-overflow-tooltip />
          <el-table-column prop="createSource" label="创建来源" min-width="100">
            <template #default="{ row }">
              <el-tag :type="row.createSource === '集团' ? 'primary' : 'success'" size="small">{{ row.createSource }}</el-tag>
            </template>
          </el-table-column>
          <el-table-column prop="joinDate" label="入职时间" min-width="120" show-overflow-tooltip />
          <el-table-column prop="status" label="状态" min-width="100">
            <template #default="{ row }">
              <el-tag :type="getStaffStatusType(row.status)" size="small">{{ row.status }}</el-tag>
            </template>
          </el-table-column>
          <el-table-column label="操作" width="320" fixed="right">
            <template #default="{ row }">
              <el-button 
                style="background-color: #4C9DFF; border-color: #4C9DFF; color: white;" 
                size="small" 
                @click="handleEdit(row)"
              >
                编辑
              </el-button>
              <el-button 
                style="background-color: #4C9DFF; border-color: #4C9DFF; color: white;" 
                size="small" 
                @click="handleExtend(row)"
              >
                延期
              </el-button>
              <el-button 
                :style="{ backgroundColor: row.status === '启用' ? '#A0CFFF' : '#4C9DFF', borderColor: row.status === '启用' ? '#A0CFFF' : '#4C9DFF', color: 'white' }"
                size="small" 
                @click="handleEnable(row)"
                :disabled="row.status === '启用'"
              >
                启用
              </el-button>
              <el-button 
                style="background-color: #FFA726; border-color: #FFA726; color: white;" 
                size="small" 
                @click="handleDisable(row)"
                :disabled="row.status === '禁用'"
              >
                禁用
              </el-button>
              <el-button 
                style="background-color: #EC808D; border-color: #EC808D; color: white;" 
                size="small" 
                @click="handleDelete(row)"
              >
                删除
              </el-button>
            </template>
          </el-table-column>
        </el-table>
        
        <el-pagination
          v-model:current-page="currentPage"
          :page-size="pageSize"
          :total="total"
          layout="total, prev, pager, next"
          style="margin-top: 20px; text-align: right;"
        />
      </el-card>
    </div>

    <!-- 变更管理员弹窗 -->
    <el-dialog
      v-model="changeAdminDialogVisible"
      :title="showAdminReview ? (selectedVerificationMethod === 'sms' ? '管理员变更成功' : '变更管理员审核结果') : '变更管理员'"
      width="800px"
      :before-close="handleDialogClose"
    >
      <!-- 审核结果页面 -->
      <div v-if="showAdminReview" style="padding: 20px;">
        <!-- 短信验证成功界面 -->
        <div v-if="selectedVerificationMethod === 'sms'">
          <el-result
            icon="success"
            title="管理员变更成功"
            sub-title="新管理员信息已生效，变更完成"
          >
            <template #extra>
              <div style="text-align: center; margin-top: 20px;">
                <el-button type="primary" @click="handleDialogClose">完成</el-button>
              </div>
            </template>
          </el-result>
        </div>
        
        <!-- 企业验证审核结果界面 -->
        <div v-else>
          <el-result
            :icon="getReviewIcon(reviewForm.status)"
            :title="getReviewTitle(reviewForm.status)"
            :sub-title="getReviewSubtitle(reviewForm.status)"
          >
            <template #extra>
              <div style="text-align: left; margin-top: 20px;">
                <el-descriptions :column="2" border>
                  <el-descriptions-item label="原管理员">{{ reviewForm.originalName ? maskName(reviewForm.originalName) : '-' }}</el-descriptions-item>
                  <el-descriptions-item label="原手机号">{{ reviewForm.originalPhone ? maskPhone(reviewForm.originalPhone) : '-' }}</el-descriptions-item>
                  <el-descriptions-item label="新管理员">{{ maskName(reviewForm.newName) }}</el-descriptions-item>
                  <el-descriptions-item label="新手机号">{{ maskPhone(reviewForm.newPhone) }}</el-descriptions-item>
                  <el-descriptions-item label="提交时间">{{ reviewForm.submitTime }}</el-descriptions-item>
                </el-descriptions>
                
                <div style="margin-top: 20px; text-align: center;">
                  <el-button type="primary" @click="handleDialogClose">关闭</el-button>
                  <el-button v-if="reviewForm.status === 'pending'" @click="reSubmitApplication">重新提交</el-button>
                </div>
                
                <div style="margin-top: 15px; text-align: center;">
                  <span 
                    style="color: #4C9DFF; font-size: 13px; cursor: pointer; text-decoration: underline;"
                    @click="simulateApprovalSuccess"
                    v-if="reviewForm.status === 'pending'"
                  >
                    模拟审核成功结果
                  </span>
                </div>
              </div>
            </template>
          </el-result>
        </div>
      </div>

      <!-- 申请表单页面 - 多步骤流程 -->
      <div v-else>
        <!-- 第一步：验证方式选择 -->
        <div v-if="adminFlowStep === 'method-select' && !originalAdminVerified && !businessVerified" style="padding: 30px;">
          <h3 style="text-align: center; margin-bottom: 30px; color: #303133;">请选择验证方式</h3>
          
          <div style="display: flex; gap: 20px; justify-content: center;">
            <!-- 短信验证码选项 -->
            <div 
              class="method-card" 
              @click="selectVerificationMethod('sms')"
              style="flex: 1; max-width: 300px; padding: 30px; border: 2px solid #409EFF; border-radius: 8px; background-color: #ecf5ff; cursor: pointer; transition: all 0.3s;"
            >
              <div style="text-align: center;">
                <el-icon style="font-size: 48px; color: #409EFF; margin-bottom: 15px;"><Phone /></el-icon>
                <h4 style="margin: 0 0 10px 0; color: #303133;">短信验证码</h4>
                <p style="margin: 0; color: #606266; font-size: 14px;">使用原管理员手机号进行短信验证</p>
                <p style="margin: 10px 0 0 0; color: #409EFF; font-size: 12px;">快速验证 • 即时生效</p>
              </div>
            </div>
            
            <!-- 无法收取验证码选项 -->
            <div 
              class="method-card" 
              @click="selectVerificationMethod('upload')"
              style="flex: 1; max-width: 300px; padding: 30px; border: 2px solid #67C23A; border-radius: 8px; background-color: #f0f9ff; cursor: pointer; transition: all 0.3s;"
            >
              <div style="text-align: center;">
                <el-icon style="font-size: 48px; color: #67C23A; margin-bottom: 15px;"><Document /></el-icon>
                <h4 style="margin: 0 0 10px 0; color: #303133;">无法收取验证码</h4>
                <p style="margin: 0; color: #606266; font-size: 14px;">通过营业执照验证法定代表人身份</p>
                <p style="margin: 10px 0 0 0; color: #67C23A; font-size: 12px;">企业验证 • 安全可靠</p>
              </div>
            </div>
          </div>
          

        </div>

        <!-- 第二步：短信验证 - 验证原管理员身份 -->
        <div v-else-if="adminFlowStep === 'sms-verify'" style="padding: 30px;">
          <!-- 短信验证流程步骤 -->
          <div style="text-align: center; margin-bottom: 30px;">
            <div style="display: inline-flex; align-items: center; gap: 20px;">
              <!-- 步骤1：验证原管理员身份 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">1</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">验证原管理员身份</span>
              </div>
              
              <!-- 步骤箭头 -->
              <div style="width: 40px; height: 2px; background: #e8e8e8; position: relative;">
                <el-icon style="position: absolute; right: -10px; top: -7px; color: #e8e8e8;"><ArrowRight /></el-icon>
              </div>
              
              <!-- 步骤2：填写新管理员信息 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #f0f0f0; color: #999; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">2</span>
                <span style="color: #999; font-size: 14px; font-weight: 600;">填写新管理员信息</span>
              </div>
            </div>
          </div>
          <el-form :model="adminForm" label-width="120px">
            <el-form-item label="原管理员姓名：">
              <el-input v-model="adminForm.originalName" readonly style="background-color: #f5f7fa;" />
            </el-form-item>
            
            <el-form-item label="原管理员号码：">
              <el-input v-model="adminForm.originalPhone" readonly style="background-color: #f5f7fa;">
                <template #append>
                  <el-button @click="sendOriginalCode" :disabled="originalCodeCountdown > 0">
                    {{ originalCodeCountdown > 0 ? `${originalCodeCountdown}秒后重发` : '获取验证码' }}
                  </el-button>
                </template>
              </el-input>
            </el-form-item>
            
            <el-form-item label="图形验证码：">
              <div style="display: flex; gap: 10px;">
                <el-input v-model="adminForm.originalCaptcha" placeholder="请输入图形验证码" style="width: 150px;" />
                <div style="width: 120px; height: 40px; background: #f5f5f5; display: flex; align-items: center; justify-content: center; border: 1px solid #dcdfe6; border-radius: 4px; cursor: pointer;" @click="refreshOriginalCaptcha">
                  <span style="color: #666; font-size: 16px; font-weight: bold;">{{ originalCaptchaText }}</span>
                </div>
              </div>
            </el-form-item>
            
            <el-form-item label="短信验证码：">
              <el-input v-model="adminForm.originalCode" placeholder="请输入短信验证码" />
            </el-form-item>
          </el-form>
          

        </div>

        <!-- 第二步：营业执照验证 -->
        <div v-else-if="adminFlowStep === 'business-verify'" style="padding: 30px;">
          <!-- 企业资质验证流程步骤 -->
          <div style="text-align: center; margin-bottom: 30px;">
            <div style="display: inline-flex; align-items: center; gap: 15px;">
              <!-- 步骤1：企业资质验证 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">1</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">企业资质验证</span>
              </div>
              
              <!-- 步骤箭头 -->
              <div style="width: 30px; height: 2px; background: #e8e8e8; position: relative;">
                <el-icon style="position: absolute; right: -10px; top: -7px; color: #e8e8e8;"><ArrowRight /></el-icon>
              </div>
              
              <!-- 步骤2：人脸验证 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #f0f0f0; color: #999; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">2</span>
                <span style="color: #999; font-size: 14px; font-weight: 600;">人脸验证</span>
              </div>
              
              <!-- 步骤箭头 -->
              <div style="width: 30px; height: 2px; background: #e8e8e8; position: relative;">
                <el-icon style="position: absolute; right: -10px; top: -7px; color: #e8e8e8;"><ArrowRight /></el-icon>
              </div>
              
              <!-- 步骤3：填写新管理员信息 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #f0f0f0; color: #999; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">3</span>
                <span style="color: #999; font-size: 14px; font-weight: 600;">填写新管理员信息</span>
              </div>
            </div>
          </div>
          <el-form :model="businessForm" label-width="120px">
            <el-form-item label="营业执照：" required>
              <div style="width: 100%; max-width: 300px;">
                <el-button 
                  type="primary" 
                  @click="$refs.businessLicenseUpload.click()"
                  :disabled="businessForm.businessLicenseFile"
                  style="width: 100px;"
                >
                  <el-icon style="margin-right: 5px;"><upload-filled /></el-icon>
                  上传
                </el-button>
                
                <!-- 红色字体注释 -->
                <div style="color: #ff4d4f; font-size: 12px; margin-top: 5px; line-height: 1.4;">
                  * 请上传清晰、完整的营业执照照片，确保信息可识别
                </div>
                
                <input 
                  ref="businessLicenseUpload"
                  type="file" 
                  accept="image/*" 
                  style="display: none"
                  @change="handleBusinessLicenseUpload"
                >
                
                <div v-if="businessForm.businessLicenseFile" style="margin-top: 10px;">
                  <el-tag type="success" size="small">
                    <el-icon style="margin-right: 3px;"><Check /></el-icon>
                    已上传
                  </el-tag>
                </div>
              </div>
            </el-form-item>
            
            <!-- 身份证正面 -->
            <el-form-item label="身份证正面：" required>
              <div style="width: 100%; max-width: 300px;">
                <el-button 
                  type="primary" 
                  @click="$refs.idCardFrontUpload.click()"
                  :disabled="businessForm.idCardFrontFile"
                  style="width: 100px;"
                >
                  <el-icon style="margin-right: 5px;"><upload-filled /></el-icon>
                  上传
                </el-button>
                
                <!-- 红色字体注释 -->
                <div style="color: #ff4d4f; font-size: 12px; margin-top: 5px; line-height: 1.4;">
                  * 请上传身份证正面，确保姓名、照片、身份证号清晰可见
                </div>
                
                <input 
                  ref="idCardFrontUpload"
                  type="file" 
                  accept="image/*" 
                  style="display: none"
                  @change="handleIdCardFrontUpload"
                >
                
                <div v-if="businessForm.idCardFrontFile" style="margin-top: 10px;">
                  <el-tag type="success" size="small">
                    <el-icon style="margin-right: 3px;"><Check /></el-icon>
                    已上传
                  </el-tag>
                </div>
              </div>
            </el-form-item>
            
            <!-- 身份证反面 -->
            <el-form-item label="身份证反面：" required>
              <div style="width: 100%; max-width: 300px;">
                <el-button 
                  type="primary" 
                  @click="$refs.idCardBackUpload.click()"
                  :disabled="businessForm.idCardBackFile"
                  style="width: 100px;"
                >
                  <el-icon style="margin-right: 5px;"><upload-filled /></el-icon>
                  上传
                </el-button>
                
                <!-- 红色字体注释 -->
                <div style="color: #ff4d4f; font-size: 12px; margin-top: 5px; line-height: 1.4;">
                  * 请上传身份证反面，确保有效期、签发机关清晰可见
                </div>
                
                <input 
                  ref="idCardBackUpload"
                  type="file" 
                  accept="image/*" 
                  style="display: none"
                  @change="handleIdCardBackUpload"
                >
                
                <div v-if="businessForm.idCardBackFile" style="margin-top: 10px;">
                  <el-tag type="success" size="small">
                    <el-icon style="margin-right: 3px;"><Check /></el-icon>
                    已上传
                  </el-tag>
                </div>
              </div>
            </el-form-item>
            

          </el-form>
          

        </div>

        <!-- 第三步：二维码验证 -->
        <div v-else-if="adminFlowStep === 'qrcode-verify'" style="padding: 30px;">
          <!-- 企业资质验证流程步骤 -->
          <div style="text-align: center; margin-bottom: 30px;">
            <div style="display: inline-flex; align-items: center; gap: 15px;">
              <!-- 步骤1：企业资质验证 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">1</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">企业资质验证</span>
              </div>
              
              <!-- 步骤箭头 -->
              <div style="width: 30px; height: 2px; background: #e8e8e8; position: relative;">
                <el-icon style="position: absolute; right: -10px; top: -7px; color: #e8e8e8;"><ArrowRight /></el-icon>
              </div>
              
              <!-- 步骤2：人脸验证 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">2</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">人脸验证</span>
              </div>
              
              <!-- 步骤箭头 -->
              <div style="width: 30px; height: 2px; background: #e8e8e8; position: relative;">
                <el-icon style="position: absolute; right: -10px; top: -7px; color: #e8e8e8;"><ArrowRight /></el-icon>
              </div>
              
              <!-- 步骤3：填写新管理员信息 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #f0f0f0; color: #999; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">3</span>
                <span style="color: #999; font-size: 14px; font-weight: 600;">填写新管理员信息</span>
              </div>
            </div>
          </div>
          
          <div style="text-align: center; padding: 20px;">
            <!-- 人脸验证区域 -->
            <div style="margin-top: 20px;">
              <h4 style="margin-bottom: 15px;">法人人脸识别验证</h4>
              
              <div style="display: flex; flex-direction: column; align-items: center; gap: 15px;">
                <!-- 二维码显示区域 -->
                <div style="width: 200px; height: 200px; border: 2px dashed #409EFF; display: flex; flex-direction: column; align-items: center; justify-content: center; background-color: #f8f9fa;">
                  <el-icon style="font-size: 48px; color: #409EFF; margin-bottom: 10px;"><Grid /></el-icon>
                  <span style="color: #606266; font-size: 12px;">{{ faceVerificationStatus }}</span>
                </div>
                
                <p style="margin: 0; color: #606266; font-size: 14px;">
                  请使用手机微信扫描二维码，在手机端进行人脸识别验证
                </p>
                
                <el-button 
                  type="primary" 
                  @click="generateQRCode"
                  :loading="qrCodeLoading"
                >
                  {{ qrCodeLoading ? '生成中...' : '重新生成二维码' }}
                </el-button>
                
                <!-- 操作说明按钮 -->
                <a 
                  href="face-verification.html" 
                  target="_blank"
                  style="display: inline-block; margin-top: 5px; padding: 8px 16px; border: 1px solid #dcdfe6; border-radius: 4px; color: #606266; text-decoration: none; font-size: 14px;"
                  @click="handleFaceVerificationClick"
                >
                  点击查看人脸识别界面
                </a>
                
                <!-- 结果通过按钮 -->
                <el-button 
                  v-if="faceVerificationResult"
                  type="success" 
                  @click="handleResultPass"
                  style="margin-top: 15px;"
                >
                  结果通过
                </el-button>
              </div>
            </div>
          </div>
        </div>

        <!-- 第四步：新管理员信息表单 -->
        <div v-else-if="adminFlowStep === 'new-admin-form'" style="padding: 30px;">
          <!-- 根据验证方式显示不同的流程步骤 -->
          <div v-if="selectedVerificationMethod === 'sms'" style="text-align: center; margin-bottom: 30px;">
            <!-- 短信验证流程 -->
            <div style="display: inline-flex; align-items: center; gap: 20px;">
              <!-- 步骤1：验证原管理员身份 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">1</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">验证原管理员身份</span>
              </div>
              
              <!-- 步骤箭头 -->
              <div style="width: 40px; height: 2px; background: #e8e8e8; position: relative;">
                <el-icon style="position: absolute; right: -10px; top: -7px; color: #e8e8e8;"><ArrowRight /></el-icon>
              </div>
              
              <!-- 步骤2：填写新管理员信息 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">2</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">填写新管理员信息</span>
              </div>
            </div>
          </div>
          
          <div v-else style="text-align: center; margin-bottom: 30px;">
            <!-- 企业资质验证流程 -->
            <div style="display: inline-flex; align-items: center; gap: 15px;">
              <!-- 步骤1：企业资质验证 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">1</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">企业资质验证</span>
              </div>
              
              <!-- 步骤箭头 -->
              <div style="width: 30px; height: 2px; background: #e8e8e8; position: relative;">
                <el-icon style="position: absolute; right: -10px; top: -7px; color: #e8e8e8;"><ArrowRight /></el-icon>
              </div>
              
              <!-- 步骤2：人脸验证 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">2</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">人脸验证</span>
              </div>
              
              <!-- 步骤箭头 -->
              <div style="width: 30px; height: 2px; background: #e8e8e8; position: relative;">
                <el-icon style="position: absolute; right: -10px; top: -7px; color: #e8e8e8;"><ArrowRight /></el-icon>
              </div>
              
              <!-- 步骤3：填写新管理员信息 -->
              <div style="display: flex; align-items: center;">
                <span style="background: #1890ff; color: white; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 14px; font-weight: bold; margin-right: 8px;">3</span>
                <span style="color: #1890ff; font-size: 14px; font-weight: 600;">填写新管理员信息</span>
              </div>
            </div>
          </div>
          
          <el-form :model="adminForm" label-width="120px">
            <el-form-item label="新管理员姓名：" required>
              <el-input v-model="adminForm.newName" placeholder="请输入新管理员姓名" />
            </el-form-item>
            
            <el-form-item label="新管理员号码：" required>
              <el-input v-model="adminForm.newPhone" placeholder="请输入新管理员手机号码">
                <template #append>
                  <el-button @click="sendNewCode" :disabled="newCodeCountdown > 0">
                    {{ newCodeCountdown > 0 ? `${newCodeCountdown}秒后重发` : '获取验证码' }}
                  </el-button>
                </template>
              </el-input>
            </el-form-item>
            
            <el-form-item label="图形验证码：">
              <div style="display: flex; gap: 10px;">
                <el-input v-model="adminForm.newCaptcha" placeholder="请输入图形验证码" style="width: 150px;" />
                <div style="width: 120px; height: 40px; background: #f5f5f5; display: flex; align-items: center; justify-content: center; border: 1px solid #dcdfe6; border-radius: 4px; cursor: pointer;" @click="refreshNewCaptcha">
                  <span style="color: #666; font-size: 16px; font-weight: bold;">{{ newCaptchaText }}</span>
                </div>
              </div>
            </el-form-item>
            
            <el-form-item label="验证码：">
              <el-input v-model="adminForm.newCode" placeholder="请输入验证码" />
            </el-form-item>
          </el-form>
          

        </div>

      </div>
      
      <!-- Footer 只在新管理员信息表单页面显示确认按钮 -->
      <template #footer v-if="!showAdminReview && adminFlowStep === 'new-admin-form'">
        <div style="display: flex; justify-content: flex-end; gap: 10px;">
          <el-button @click="handleDialogClose">取消</el-button>
          <div style="margin-right: 30px;">
            <el-button type="primary" @click="submitNewAdminInfo">确认变更</el-button>
          </div>
        </div>
      </template>
      
      <!-- Footer 在其他页面只显示返回按钮 -->
      <template #footer v-else-if="!showAdminReview && adminFlowStep === 'method-select'">
        <div style="display: flex; justify-content: center; gap: 10px;">
          <el-button @click="handleDialogClose">取消</el-button>
        </div>
      </template>
      
      <!-- Footer 在验证页面显示返回和继续按钮 -->
      <template #footer v-else-if="!showAdminReview && (adminFlowStep === 'sms-verify' || adminFlowStep === 'business-verify')">
        <div style="display: flex; justify-content: flex-end; gap: 10px;">
          <el-button @click="backToMethodSelect" v-if="!originalAdminVerified && !businessVerified">返回</el-button>
          <div style="margin-right: 30px;">
            <el-button 
              v-if="adminFlowStep === 'sms-verify'" 
              type="primary" 
              @click="verifyOriginalAdmin"
            >
              验证身份
            </el-button>
            <el-button 
              v-else-if="adminFlowStep === 'business-verify'" 
              type="primary" 
              @click="continueToFaceVerification" 
              :disabled="!isDocumentsComplete"
            >
              继续
            </el-button>
          </div>
        </div>
      </template>
      
      <!-- Footer 在二维码验证页面只显示返回按钮 -->
      <template #footer v-else-if="!showAdminReview && adminFlowStep === 'qrcode-verify'">
        <div style="display: flex; justify-content: center; gap: 10px;">
          <el-button @click="handleDialogClose">取消</el-button>
        </div>
      </template>
    </el-dialog>

      <!-- 手机界面预览对话框 -->
      <el-dialog
        v-model="showMobileGuide"
        title="人脸识别界面预览"
        width="500px"
        :before-close="() => showMobileGuide = false"
        class="face-recognition-dialog"
      >
        <div style="padding: 20px;">
          <!-- 手机框架模拟 - 微信风格设计 -->
          <div style="width: 375px; height: 667px; margin: 0 auto; border: 8px solid #000; border-radius: 32px; background: #000; position: relative; box-shadow: 0 20px 40px rgba(0,0,0,0.5);">
            <!-- 手机顶部刘海 -->
            <div style="height: 44px; background: #000; border-radius: 32px 32px 0 0; display: flex; align-items: center; justify-content: center; position: relative;">
              <div style="width: 120px; height: 24px; background: #1a1a1a; border-radius: 12px; display: flex; align-items: center; justify-content: center;">
                <span style="color: #fff; font-size: 12px; font-weight: 500;">微信人脸识别</span>
              </div>
            </div>
            
            <!-- 手机屏幕 -->
            <div style="height: 579px; background: #000; overflow: hidden; position: relative;">
              
              <!-- 人脸识别界面 - 微信风格 -->
              <div style="position: relative; width: 100%; height: 100%; background: #000;">
                <!-- 摄像头预览区域 -->
                <div style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: #000;">
                  <!-- 扫描网格背景 -->
                  <div style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: 
                    linear-gradient(90deg, transparent 24px, rgba(255,255,255,0.03) 25px),
                    linear-gradient(0deg, transparent 24px, rgba(255,255,255,0.03) 25px);
                    background-size: 25px 25px;">
                  </div>
                  
                  <!-- 人脸识别框 -->
                  <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 280px; height: 280px; border: 2px solid #07C160; border-radius: 8px; animation: pulse 2s infinite;">
                    <!-- 四角指示器 -->
                    <div style="position: absolute; top: -2px; left: -2px; width: 20px; height: 20px; border-top: 3px solid #07C160; border-left: 3px solid #07C160; border-top-left-radius: 4px; animation: cornerPulse 1.5s infinite;"></div>
                    <div style="position: absolute; top: -2px; right: -2px; width: 20px; height: 20px; border-top: 3px solid #07C160; border-right: 3px solid #07C160; border-top-right-radius: 4px; animation: cornerPulse 1.5s infinite 0.5s;"></div>
                    <div style="position: absolute; bottom: -2px; left: -2px; width: 20px; height: 20px; border-bottom: 3px solid #07C160; border-left: 3px solid #07C160; border-bottom-left-radius: 4px; animation: cornerPulse 1.5s infinite 1s;"></div>
                    <div style="position: absolute; bottom: -2px; right: -2px; width: 20px; height: 20px; border-bottom: 3px solid #07C160; border-right: 3px solid #07C160; border-bottom-right-radius: 4px; animation: cornerPulse 1.5s infinite 1.5s;"></div>
                    
                    <!-- 扫描线 -->
                    <div v-if="!faceRecognitionSuccess" style="position: absolute; top: 0; left: 0; width: 100%; height: 2px; background: linear-gradient(90deg, transparent, #07C160, transparent); animation: scan 2s infinite; box-shadow: 0 0 8px #07C160;"></div>
                  </div>
                  
                  <!-- 成功状态 -->
                  <div v-if="faceRecognitionSuccess" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(7, 193, 96, 0.1); display: flex; align-items: center; justify-content: center; animation: successFade 0.5s ease-in;">
                    <div style="text-align: center; color: #fff;">
                      <div style="width: 60px; height: 60px; background: #07C160; border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 15px; box-shadow: 0 4px 15px rgba(7, 193, 96, 0.5);">
                        <el-icon style="color: #fff; font-size: 30px;"><Check /></el-icon>
                      </div>
                      <p style="margin: 0; font-size: 16px; font-weight: 500;">验证成功</p>
                    </div>
                  </div>
                </div>
                
                <!-- 顶部提示文字 -->
                <div style="position: absolute; top: 80px; left: 0; width: 100%; text-align: center; color: #fff;">
                  <h3 style="margin: 0 0 8px 0; font-size: 18px; font-weight: 500;">法定代表人身份验证</h3>
                  <p style="margin: 0; font-size: 14px; color: #999;">请将脸部对准识别框</p>
                </div>
                
                <!-- 底部操作区域 -->
                <div style="position: absolute; bottom: 40px; left: 0; width: 100%; padding: 0 30px;">
                  <!-- 识别状态指示器 -->
                  <div v-if="!faceRecognitionSuccess" style="margin-bottom: 30px; text-align: center;">
                    <div style="display: inline-flex; align-items: center; background: rgba(255,255,255,0.1); border-radius: 20px; padding: 8px 16px;">
                      <div style="display: flex; align-items: center; gap: 6px;">
                        <div v-for="i in 3" :key="i" 
                          :style="{
                            width: '8px',
                            height: '8px',
                            borderRadius: '50%',
                            background: '#07C160',
                            animation: `dotPulse 1.5s infinite ${(i-1)*0.3}s`
                          }"></div>
                      </div>
                      <span style="color: #07C160; font-size: 13px; margin-left: 8px;">识别中...</span>
                    </div>
                  </div>
                  
                  <!-- 操作按钮 -->
                  <div style="display: flex; justify-content: center; gap: 15px;">
                    <el-button 
                      v-if="!faceRecognitionSuccess"
                      type="primary" 
                      size="large" 
                      :disabled="!agreeToPrivacy"
                      @click="startFaceRecognition"
                      style="min-width: 140px; height: 44px; font-size: 16px; font-weight: 500; border-radius: 22px; background: #07C160; border: none; box-shadow: 0 4px 15px rgba(7, 193, 96, 0.3);"
                    >
                      开始识别
                    </el-button>
                    
                    <el-button 
                      type="success" 
                      size="large"
                      @click="completeFaceRecognition"
                      v-if="faceRecognitionSuccess"
                      style="min-width: 140px; height: 44px; font-size: 16px; font-weight: 500; border-radius: 22px; background: #07C160; border: none; box-shadow: 0 4px 15px rgba(7, 193, 96, 0.3);"
                    >
                      完成
                    </el-button>
                  </div>
                </div>
                
                <!-- 隐私协议 -->
                <div v-if="!faceRecognitionSuccess" style="position: absolute; bottom: 120px; left: 0; width: 100%; padding: 0 40px;">
                  <label style="display: flex; align-items: center; justify-content: center; cursor: pointer; color: #999; font-size: 13px; line-height: 1.4;">
                    <input type="checkbox" style="margin-right: 8px;" v-model="agreeToPrivacy">
                    <span>我已阅读并同意</span>
                    <span style="color: #07C160; margin: 0 4px;">《人脸识别服务协议》</span>
                    <span>和</span>
                    <span style="color: #07C160; margin: 0 4px;">《隐私保护政策》</span>
                  </label>
                </div>
              </div>
            </div>
            
            <!-- 手机底部Home条 -->
            <div style="height: 44px; background: #000; border-radius: 0 0 32px 32px; display: flex; align-items: center; justify-content: center;">
              <div style="width: 120px; height: 4px; background: #fff; border-radius: 2px; opacity: 0.3;"></div>
            </div>
          </div>
          
          <div style="margin-top: 20px; text-align: center;">
            <p style="margin: 0; color: #666; font-size: 13px; background: #f5f5f5; padding: 10px; border-radius: 6px;">
              💡 这是扫码后手机上显示的微信人脸识别界面预览
            </p>
          </div>
        </div>
        
        <template #footer>
          <div style="text-align: center;">
            <el-button 
              @click="showMobileGuide = false"
              style="background: #909399; border: none; color: white; border-radius: 6px; padding: 10px 24px;"
            >
              关闭预览
            </el-button>
          </div>
        </template>
      </el-dialog>


    <!-- 邀请员工审核内容 -->
    <div v-if="activeTab === 'invite'" class="tab-content">
      <el-card>
        <template #header>
          <div style="display: flex; justify-content: space-between; align-items: center;">
            <div>
              <el-input
                v-model="inviteSearchKeyword"
                placeholder="搜索员工姓名、手机号或邮箱"
                style="width: 300px; margin-right: 10px;"
                clearable
              >
                <template #prefix>
                  <el-icon><Search /></el-icon>
                </template>
              </el-input>
              
              <el-select v-model="statusFilter" placeholder="审核状态" style="width: 150px; margin-right: 10px">
                <el-option label="全部" value="" />
                <el-option label="待审核" value="pending" />
                <el-option label="已通过" value="approved" />
                <el-option label="已拒绝" value="rejected" />
              </el-select>

              <el-date-picker
                v-model="dateRange"
                type="daterange"
                range-separator="至"
                start-placeholder="开始日期"
                end-placeholder="结束日期"
                style="width: 240px; margin-right: 10px"
                format="YYYY-MM-DD"
                value-format="YYYY-MM-DD"
              />

              <el-button type="primary" @click="handleInviteSearch">
                <el-icon><Search /></el-icon>
                搜索
              </el-button>
              

            </div>
          </div>
        </template>
        
        <el-table :data="inviteData" style="width: 100%" v-loading="inviteLoading">
          <el-table-column prop="inviteCode" label="邀请码" width="120" />
          <el-table-column prop="staffName" label="员工姓名" width="120" />
          <el-table-column prop="phone" label="手机号" width="130" />
          <el-table-column prop="email" label="邮箱" min-width="180">
            <template #default="{ row }">
              <el-tooltip :content="row.email" placement="top" :disabled="row.email.length <= 25">
                <span>{{ row.email.length > 25 ? row.email.substring(0, 25) + '...' : row.email }}</span>
              </el-tooltip>
            </template>
          </el-table-column>
          <el-table-column prop="position" label="申请职位" width="120" />
          <el-table-column prop="inviter" label="邀请人" width="120" />
          <el-table-column prop="inviteTime" label="邀请时间" width="160">
            <template #default="{ row }">
              {{ formatDate(row.inviteTime) }}
            </template>
          </el-table-column>
          <el-table-column prop="status" label="状态" width="100">
            <template #default="{ row }">
              <el-tag 
                :type="getStatusType(row.status)"
                size="small"
              >
                {{ getStatusText(row.status) }}
              </el-tag>
            </template>
          </el-table-column>
          <el-table-column label="操作" width="180" fixed="right">
            <template #default="{ row }">
              <el-button 
                v-if="row.status === 'pending'"
                type="success" 
                size="small"
                @click="approveInvite(row)"
              >
                通过
              </el-button>
              <el-button 
                v-if="row.status === 'pending'"
                type="danger" 
                size="small"
                @click="rejectInvite(row)"
              >
                拒绝
              </el-button>
              <el-button 
                type="primary" 
                size="small"
                @click="viewInviteDetails(row)"
              >
                详情
              </el-button>
            </template>
          </el-table-column>
        </el-table>
        
        <el-pagination
          v-model:current-page="inviteCurrentPage"
          :page-size="invitePageSize"
          :total="inviteTotal"
          layout="total, prev, pager, next"
          style="margin-top: 20px; text-align: right;"
        />
      </el-card>
    </div>
  </div>

  <!-- 功能说明：变更超级管理员功能模块 - 底部独立区域 -->
  <div style="position: fixed; bottom: 0; left: 0; right: 0; z-index: 1000; background-color: #f8f9fa; border-top: 1px solid #e9ecef;">
    <div style="max-width: 100%; margin: 0 auto; padding: 15px 20px;">
      <div style="padding: 12px 16px; background-color: #fff3cd; border: 1px solid #ffeaa7; border-radius: 6px; font-size: 13px; color: #856404; box-shadow: 0 -2px 4px rgba(0,0,0,0.1);">
        <div style="display: flex; align-items: flex-start; gap: 10px;">
          <span style="font-weight: bold; color: #dc3545; white-space: nowrap; font-size: 14px;">🔴 新功能说明：</span>
          <div style="flex: 1;">
            <p style="margin: 0 0 5px 0; line-height: 1.5;">1. <strong>点击变更超级管理员</strong>，展示两种验证方式：（1原管理员短信验证2.无法获取验证的上传企业资质验证）</p>
            <p style="margin: 0 0 5px 0; line-height: 1.5;">2. <strong>如果选择短信验证</strong>则需要系统回显原管理员是谁，回显在界面上然后验证图形验证码后获取验证码，验证成功则进入修改管理员界面</p>
            <p style="margin: 0 0 5px 0; line-height: 1.5;">3. <strong>如果选择无法获取验证码</strong>则需要先上传营业执照信息和身份证正反面信息和宝点管家匹配，匹配通过则可以进行下一步，匹配不通过则提示匹配不通过，请找宝点工作人员协助。</p>
            <p style="margin: 0; line-height: 1.5;">4. <strong>如果企业资质通过</strong>则，进入人脸验证界面，进入界面会显示二维码，客户通过微信扫一扫，扫系统展示的二维码进行人脸验证，人脸和上传的身份证信息做匹配，匹配成功则进入新管理员填写界面</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { Search, Refresh, Plus, Clock, User, Phone, Document, Grid, Check, UploadFilled } from '@element-plus/icons-vue'

// Tab切换相关
const activeTab = ref('staff')

// 员工管理相关
const searchKeyword = ref('')
const staffNameFilter = ref('')
const phoneFilter = ref('')
const staffIdFilter = ref('')
const statusFilter = ref('')
const createSourceFilter = ref('')
const positionFilter = ref('')
const currentPage = ref(1)
const pageSize = ref(10)
const total = ref(100)
const selectedRows = ref([])
const tableLoading = ref(false)

// 变更管理员相关
const changeAdminDialogVisible = ref(false)
const showAdminReview = ref(false) // 控制显示申请表单还是审核结果
const currentAdminInfo = ref({
  name: '',
  phone: ''
}) // 当前管理员信息，用于变更完成后回显

// 新流程状态控制
const adminFlowStep = ref('method-select') // 流程步骤：'method-select', 'sms-verify', 'business-verify', 'qrcode-verify', 'new-admin-form'
const selectedVerificationMethod = ref('') // 选择的验证方式：'sms' 或 'upload'
const originalAdminVerified = ref(false) // 原管理员是否已验证
const businessVerified = ref(false) // 企业验证是否通过

// 手机操作说明对话框
const showMobileGuide = ref(false)
// 手机界面状态
const mobileStep = ref('auth') // 'auth' 实名授权界面, 'face' 人脸识别界面
const faceRecognitionSuccess = ref(false) // 人脸识别是否成功
const agreeToPrivacy = ref(false) // 是否同意隐私协议
// 人脸验证结果状态
const faceVerificationResult = ref(false) // 人脸验证是否通过并显示结果按钮

// 文件上传相关
const businessVerificationLoading = ref(false) // 文件验证加载状态
const isDocumentsComplete = ref(false) // 文件是否上传完整

// 营业执照验证相关
const businessForm = ref({
  businessLicenseFile: null, // 营业执照文件
  idCardFrontFile: null, // 身份证正面文件
  idCardBackFile: null // 身份证反面文件
})

const businessInfo = ref({
  companyName: '',
  legalPerson: '',
  registrationNumber: '',
  status: '',
  address: ''
})

// 法人身份验证相关
const showLegalPersonVerification = ref(false) // 是否显示法人身份验证对话框
const legalPersonVerificationLoading = ref(false) // 法人验证加载状态
const legalPersonVerificationSuccess = ref(false) // 法人验证是否成功

const businessSearchLoading = ref(false)
const faceVerificationStatus = ref('点击生成二维码')
const qrCodeLoading = ref(false)
const originalCodeCountdown = ref(0)
const newCodeCountdown = ref(0)
const originalCaptchaText = ref('')
const newCaptchaText = ref('')
const adminForm = ref({
  originalName: '',
  originalPhone: '',
  originalCaptcha: '',
  originalCode: '',
  newName: '',
  newPhone: '',
  newCaptcha: '',
  newCode: ''
})

// 审核记录相关
const reviewRecords = ref([])
const reviewForm = ref({
  id: '',
  status: 'pending',
  originalName: '',
  originalPhone: '',
  newName: '',
  newPhone: '',
  submitTime: '',
  reviewTime: '',
  reviewer: '',
  remark: ''
})

// 上传资质相关
const uploadCodeCountdown = ref(0)
const uploadCaptchaText = ref('')
const extractedDocumentInfo = ref({
  businessLicenseName: '', // 营业执照上的法人姓名
  idCardName: '', // 身份证上的姓名
  idCardNumber: '', // 身份证号码
  isInfoConsistent: false // 证件信息是否一致
})
const uploadForm = ref({
  newName: '',
  newPhone: '',
  captcha: '',
  verifyCode: '',
  businessLicense: null,
  legalPersonFront: null,
  legalPersonBack: null,
  legalPersonWithId: null
})

// 邀请审核相关
const inviteSearchKeyword = ref('')
const inviteStatusFilter = ref('')
const dateRange = ref([])
const inviteCurrentPage = ref(1)
const invitePageSize = ref(20)
const inviteTotal = ref(0)
const inviteLoading = ref(false)
const inviteData = ref([])

const staff = ref([
 {
    id: 'S001',
    name: '许占全',
    phone: '13025136328',
    position: '管理员',
    department: '管理部',
    joinDate: '2023-01-15',
    status: '启用',
    createSource: '集团',
    staffId: 'GY001'
  },
  {
    id: 'S002',
    name: '李四',
    phone: '13900139002',
    position: '收银员',
    department: '运营部',
    joinDate: '2023-03-20',
    status: '启用',
    createSource: '门店',
    staffId: 'GY002'
  },
  {
    id: 'S003',
    name: '王五',
    phone: '13900139003',
    position: '门店店长',
    department: '运营部',
    joinDate: '2023-06-10',
    status: '禁用',
    createSource: '门店',
    staffId: 'GY003'
  },
  {
    id: 'S004',
    name: '赵六',
    phone: '13900139004',
    position: '收银员',
    department: '运营部',
    joinDate: '2023-08-05',
    status: '过期',
    createSource: '门店',
    staffId: 'GY004'
  },
  {
    id: 'S005',
    name: '许占全',
    phone: '13025136328',
    position: '管理员',
    department: '管理部',
    joinDate: '2023-10-15',
    status: '启用',
    createSource: '集团',
    staffId: 'GY005'
  }
])

// 模拟邀请数据
const mockInviteData = [
  {
    id: 1,
    inviteCode: 'INV001',
    staffName: '张三',
    phone: '13812345678',
    email: 'zhangsan@example.com',
    position: '收银员',
    inviter: '李四',
    inviteTime: '2024-01-15 10:30:00',
    status: 'pending'
  },
  {
    id: 2,
    inviteCode: 'INV002',
    staffName: '王五',
    phone: '13987654321',
    email: 'wangwu@example.com',
    position: '服务员',
    inviter: '赵六',
    inviteTime: '2024-01-14 14:20:00',
    status: 'approved',
    reviewTime: '2024-01-15 09:15:00',
    reviewer: '管理员',
    remark: '审核通过'
  },
  {
    id: 3,
    inviteCode: 'INV003',
    staffName: '赵七',
    phone: '13666666666',
    email: 'zhaoqi@example.com',
    position: '店长',
    inviter: '钱八',
    inviteTime: '2024-01-13 16:45:00',
    status: 'rejected',
    reviewTime: '2024-01-14 10:30:00',
    reviewer: '管理员',
    remark: '信息不符，拒绝申请'
  }
]

// Tab切换
const switchTab = (tab) => {
  activeTab.value = tab
  if (tab === 'invite') {
    fetchInviteData()
  }
}

// 员工管理方法
const handleSelectionChange = (selection) => {
  selectedRows.value = selection
}

const handleSearch = () => {
  currentPage.value = 1
  
  // 根据筛选条件过滤数据
  let filteredData = [...staff.value]
  
  if (staffNameFilter.value) {
    filteredData = filteredData.filter(item => 
      item.name.includes(staffNameFilter.value)
    )
  }
  
  if (phoneFilter.value) {
    filteredData = filteredData.filter(item => 
      item.phone.includes(phoneFilter.value)
    )
  }
  
  if (staffIdFilter.value) {
    filteredData = filteredData.filter(item => 
      item.staffId.includes(staffIdFilter.value)
    )
  }
  
  if (statusFilter.value) {
    filteredData = filteredData.filter(item => 
      item.status === statusFilter.value
    )
  }
  
  if (createSourceFilter.value) {
    filteredData = filteredData.filter(item => 
      item.createSource === createSourceFilter.value
    )
  }
  
  if (positionFilter.value) {
    filteredData = filteredData.filter(item => 
      item.position === positionFilter.value
    )
  }
  
  // 更新表格数据
  staff.value = filteredData
  total.value = filteredData.length
  
  ElMessage.success('搜索完成')
}

const resetFilter = () => {
  staffNameFilter.value = ''
  phoneFilter.value = ''
  staffIdFilter.value = ''
  statusFilter.value = ''
  createSourceFilter.value = ''
  positionFilter.value = ''
  currentPage.value = 1
  
  // 重置为原始数据
  staff.value = [
    {
      id: 'S001',
      name: '许占全',
      phone: '13025136328',
      position: '管理员',
      department: '管理部',
      joinDate: '2023-01-15',
      status: '启用',
      createSource: '集团',
      staffId: 'GY001'
    },
    {
      id: 'S002',
      name: '李四',
      phone: '13900139002',
      position: '收银员',
      department: '运营部',
      joinDate: '2023-03-20',
      status: '启用',
      createSource: '门店',
      staffId: 'GY002'
    },
    {
      id: 'S003',
      name: '王五',
      phone: '13900139003',
      position: '门店店长',
      department: '运营部',
      joinDate: '2023-06-10',
      status: '禁用',
      createSource: '门店',
      staffId: 'GY003'
    },
    {
      id: 'S004',
      name: '赵六',
      phone: '13900139004',
      position: '收银员',
      department: '运营部',
      joinDate: '2023-08-05',
      status: '过期',
      createSource: '门店',
      staffId: 'GY004'
    },
    {
      id: 'S005',
      name: '许占全',
      phone: '13025136328',
      position: '管理员',
      department: '管理部',
      joinDate: '2023-10-15',
      status: '启用',
      createSource: '集团',
      staffId: 'GY005'
    }
  ]
  total.value = staff.value.length
  
  ElMessage.success('筛选条件已重置')
}

const handleAdd = () => {
  // 添加员工逻辑
  ElMessage.success('添加员工')
}

const handleEdit = (row) => {
  // 编辑员工逻辑
  ElMessage.success(`编辑员工: ${row.name}`)
}

const handleExtend = async (row) => {
  try {
    await ElMessageBox.confirm(
      `确认延期员工 ${row.name} 的权限？`,
      '延期确认',
      {
        confirmButtonText: '确认延期',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟延期操作
    tableLoading.value = true
    await new Promise(resolve => setTimeout(resolve, 800))
    
    // 更新状态
    row.status = '启用'
    ElMessage.success(`员工 ${row.name} 权限已延期`)
    
  } catch (error) {
    if (error !== 'cancel') {
      ElMessage.error('延期失败')
    }
  } finally {
    tableLoading.value = false
  }
}

const handleEnable = async (row) => {
  try {
    await ElMessageBox.confirm(
      `确认启用员工 ${row.name} 的权限？`,
      '启用确认',
      {
        confirmButtonText: '确认启用',
        cancelButtonText: '取消',
        type: 'success'
      }
    )
    
    // 模拟启用操作
    tableLoading.value = true
    await new Promise(resolve => setTimeout(resolve, 800))
    
    // 更新状态
    row.status = '启用'
    ElMessage.success(`员工 ${row.name} 已启用`)
    
  } catch (error) {
    if (error !== 'cancel') {
      ElMessage.error('启用失败')
    }
  } finally {
    tableLoading.value = false
  }
}

const handleDisable = async (row) => {
  try {
    await ElMessageBox.confirm(
      `确认禁用员工 ${row.name} 的权限？`,
      '禁用确认',
      {
        confirmButtonText: '确认禁用',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟禁用操作
    tableLoading.value = true
    await new Promise(resolve => setTimeout(resolve, 800))
    
    // 更新状态
    row.status = '禁用'
    ElMessage.success(`员工 ${row.name} 已禁用`)
    
  } catch (error) {
    if (error !== 'cancel') {
      ElMessage.error('禁用失败')
    }
  } finally {
    tableLoading.value = false
  }
}

const handleDelete = (row) => {
  // 删除员工逻辑
  ElMessage.success(`删除员工: ${row.name}`)
}

const handleBatchExtend = async () => {
  try {
    await ElMessageBox.confirm(
      `确认批量延期选中的 ${selectedRows.value.length} 名员工？`,
      '批量操作确认',
      {
        confirmButtonText: '确认延期',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟批量延期操作
    ElMessage.success(`已为 ${selectedRows.value.length} 名员工办理延期`)
    
    // 清空选择
    selectedRows.value = []
    
  } catch (error) {
    // 用户取消操作
  }
}

const handleChangeSuperAdmin = () => {
  // 检查是否有待审核的申请
  const pendingReview = reviewRecords.value.find(record => record.status === 'pending')
  
  if (pendingReview) {
    // 有未审核的申请，显示审核结果页面
    showAdminReview.value = true
    reviewForm.value = { ...pendingReview }
    changeAdminDialogVisible.value = true
  } else {
    // 没有待审核申请，启动新的验证流程
    showAdminReview.value = false
    changeAdminDialogVisible.value = true
    adminFlowStep.value = 'method-select' // 从选择验证方式开始
    
    // 重置所有表单和状态
    resetAllForms()
    
    // 准备原管理员信息
    prepareOriginalAdminInfo()
  }
}

// 重置所有表单
const resetAllForms = () => {
  // 重置流程状态
  adminFlowStep.value = 'method-select'
  selectedVerificationMethod.value = ''
  originalAdminVerified.value = false
  businessVerified.value = false
  
  // 重置管理员表单
  adminForm.value = {
    originalName: '',
    originalPhone: '',
    originalCaptcha: '',
    originalCode: '',
    newName: '',
    newPhone: '',
    newCaptcha: '',
    newCode: ''
  }
  
  // 重置营业执照表单
  businessForm.value = {
    registrationNumber: ''
  }
  
  businessInfo.value = {
    companyName: '',
    legalPerson: '',
    registrationNumber: '',
    status: '',
    address: ''
  }
  
  // 重置倒计时
  originalCodeCountdown.value = 0
  newCodeCountdown.value = 0
  
  // 重置验证状态
  faceVerificationStatus.value = '点击生成二维码'
  qrCodeLoading.value = false
}

// 准备原管理员信息
const prepareOriginalAdminInfo = () => {
  // 优先使用已保存的当前管理员信息作为原管理员信息
  if (currentAdminInfo.value.name && currentAdminInfo.value.phone) {
    adminForm.value.originalName = maskName(currentAdminInfo.value.name)
    adminForm.value.originalPhone = maskPhone(currentAdminInfo.value.phone)
  } else {
    // 如果没有保存的管理员信息，自动获取原管理员信息
    const currentAdmin = staff.value.find(s => s.position === '管理员')
    if (currentAdmin) {
      adminForm.value.originalName = maskName(currentAdmin.name)
      adminForm.value.originalPhone = maskPhone(currentAdmin.phone)
    } else {
      // 如果找不到管理员，使用默认数据并脱敏
      adminForm.value.originalName = maskName('许占全')
      adminForm.value.originalPhone = maskPhone('13025136328')
    }
  }
  
  // 初始化图形验证码
  refreshOriginalCaptcha()
  refreshNewCaptcha()
}

// 选择验证方式
const selectVerificationMethod = (method) => {
  selectedVerificationMethod.value = method
  if (method === 'sms') {
    adminFlowStep.value = 'sms-verify'
  } else if (method === 'upload') {
    adminFlowStep.value = 'business-verify'
  }
}

// 返回验证方式选择页面
const backToMethodSelect = () => {
  adminFlowStep.value = 'method-select'
  resetAllForms()
  prepareOriginalAdminInfo()
}

// 验证原管理员身份（短信验证）
const verifyOriginalAdmin = async () => {
  if (!adminForm.value.originalCaptcha || !adminForm.value.originalCode) {
    ElMessage.warning('请填写完整的验证信息')
    return
  }
  
  try {
    // 验证图形验证码
    if (adminForm.value.originalCaptcha.toLowerCase() !== originalCaptchaText.value.toLowerCase()) {
      ElMessage.error('图形验证码错误')
      refreshOriginalCaptcha()
      return
    }
    
    // 模拟短信验证码验证
    if (adminForm.value.originalCode === '123456') {
      originalAdminVerified.value = true
      ElMessage.success('原管理员身份验证成功！')
      
      // 延迟后进入新管理员信息填写页面
      setTimeout(() => {
        adminFlowStep.value = 'new-admin-form'
      }, 1500)
    } else {
      ElMessage.error('短信验证码错误')
    }
  } catch (error) {
    ElMessage.error('验证失败，请重试')
  }
}

// 文件上传处理函数
const handleBusinessLicenseUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    businessForm.value.businessLicenseFile = { name: file.name }
    checkDocumentsComplete()
  }
}

const handleIdCardFrontUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    businessForm.value.idCardFrontFile = { name: file.name }
    checkDocumentsComplete()
  }
}

const handleIdCardBackUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    businessForm.value.idCardBackFile = { name: file.name }
    checkDocumentsComplete()
  }
}

// 检查文件是否上传完整
const checkDocumentsComplete = () => {
  isDocumentsComplete.value = !!(businessForm.value.businessLicenseFile && 
                              businessForm.value.idCardFrontFile && 
                              businessForm.value.idCardBackFile)
  
  // 如果文件上传完整，设置businessVerified为true，启用继续按钮
  if (isDocumentsComplete.value) {
    businessVerified.value = true
  }
}

// 自动验证文件
const autoVerifyDocuments = async () => {
  businessVerificationLoading.value = true
  
  try {
    // 模拟文件验证过程
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    // 模拟验证成功后的企业信息
    businessInfo.value = {
      companyName: '鲸舰电玩城有限公司',
      legalPerson: '李四',
      registrationNumber: '91110000123456789X',
      status: '存续',
      address: '北京市朝阳区科技园区88号',
      // 法定代表人身份证信息
      idNumber: '110101199001011234',
      gender: '男',
      ethnicity: '汉',
      birthDate: '1990年1月1日',
      homeAddress: '北京市朝阳区科技园区88号',
      issuingAuthority: '北京市公安局朝阳分局',
      validityPeriod: '2010.01.01-2030.01.01'
    }
    
    ElMessage.success('文件验证成功！企业信息已提取')
    
    // 验证成功，设置状态为已验证
    businessVerified.value = true
    
  } catch (error) {
    ElMessage.error('文件验证失败，请重试')
  } finally {
    businessVerificationLoading.value = false
  }
}

// 继续到人脸验证界面
const continueToFaceVerification = async () => {
  if (!isDocumentsComplete.value) {
    ElMessage.warning('请上传所有必需的文件')
    return
  }
  
  // 直接进入二维码验证界面，不进行文件验证
  ElMessage.success('文件上传完成，正在进入法人身份验证界面...')
  
  // 直接进入二维码验证界面
  setTimeout(() => {
    adminFlowStep.value = 'qrcode-verify'
    // 自动生成二维码
    generateQRCode()
  }, 1000)
}

// 处理人脸识别链接点击
const handleFaceVerificationClick = (event) => {
  event.preventDefault()
  ElMessage.info('请使用手机微信扫描二维码，在手机端进行人脸识别验证')
  
  // 在新窗口中打开人脸识别H5页面
  const url = 'face-verification.html'
  window.open(url, '_blank', 'width=375,height=667,scrollbars=no')
}

// 处理结果通过按钮点击
const handleResultPass = () => {
  ElMessage.success('验证结果确认通过！正在进入新管理员信息填写界面...')
  
  // 延迟后进入新管理员信息填写页面
  setTimeout(() => {
    adminFlowStep.value = 'new-admin-form'
    faceVerificationResult.value = false // 重置状态
  }, 1500)
}

// 模拟验证成功
const simulateVerificationSuccess = () => {
  ElMessage.success('模拟验证成功！正在进入新管理员信息填写界面...')
  
  // 延迟后进入新管理员信息填写页面
  setTimeout(() => {
    adminFlowStep.value = 'new-admin-form'
  }, 1500)
}

// 显示法人身份验证对话框
const showLegalPersonVerificationDialog = () => {
  // 重置验证状态
  legalPersonVerificationSuccess.value = false
  legalPersonVerificationLoading.value = false
  
  // 显示对话框
  showLegalPersonVerification.value = true
}

// 模拟法人人脸验证
const simulateLegalPersonFaceVerification = async () => {
  legalPersonVerificationLoading.value = true
  
  try {
    // 模拟人脸验证过程
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    // 验证成功
    legalPersonVerificationSuccess.value = true
    ElMessage.success('法定代表人身份验证成功！')
    
  } catch (error) {
    ElMessage.error('身份验证失败，请重试')
  } finally {
    legalPersonVerificationLoading.value = false
  }
}

// 继续到二维码验证
const proceedToQRCodeVerification = () => {
  if (!legalPersonVerificationSuccess.value) {
    ElMessage.warning('请先完成法定代表人身份验证')
    return
  }
  
  // 关闭对话框
  showLegalPersonVerification.value = false
  
  // 进入二维码验证界面
  ElMessage.success('身份验证通过，正在进入二维码验证界面...')
  
  // 设置流程步骤为二维码验证
  adminFlowStep.value = 'qrcode-verify'
  
  // 生成二维码
  setTimeout(() => {
    generateQRCode()
  }, 1000)
}

// 文件验证函数
const verifyDocuments = async () => {
  const isComplete = !!(businessForm.value.businessLicenseFile && 
                      businessForm.value.idCardFrontFile && 
                      businessForm.value.idCardBackFile)
  
  if (!isComplete) {
    ElMessage.warning('请上传所有必需的文件')
    return
  }
  
  businessVerificationLoading.value = true
  
  try {
    // 模拟文件验证过程
    await new Promise(resolve => setTimeout(resolve, 3000))
    
    // 模拟验证成功后的企业信息
    businessInfo.value = {
      companyName: '鲸舰电玩城有限公司',
      legalPerson: '李四',
      registrationNumber: '91110000123456789X',
      status: '存续',
      address: '北京市朝阳区科技园区88号',
      // 法定代表人身份证信息
      idNumber: '110101199001011234',
      gender: '男',
      ethnicity: '汉',
      birthDate: '1990年1月1日',
      homeAddress: '北京市朝阳区科技园区88号',
      issuingAuthority: '北京市公安局朝阳分局',
      validityPeriod: '2010.01.01-2030.01.01'
    }
    
    ElMessage.success('文件验证成功！企业信息已提取，正在进入法人身份验证界面...')
    
    // 验证成功，进入法人身份验证界面
    setTimeout(() => {
      businessVerified.value = true
      // 显示法人身份验证对话框
      showLegalPersonVerificationDialog()
    }, 1000)
    
  } catch (error) {
    ElMessage.error('文件验证失败，请重试')
  } finally {
    businessVerificationLoading.value = false
  }
}

// 查询企业信息（企查查接口模拟）
const searchBusinessInfo = async () => {
  if (!businessForm.value.registrationNumber) {
    ElMessage.warning('请输入营业执照注册号')
    return
  }
  
  businessSearchLoading.value = true
  
  try {
    // 模拟调用企查查API
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    // 模拟企业信息（实际应该调用企查查API）
    if (businessForm.value.registrationNumber.length >= 15) {
      businessInfo.value = {
        companyName: '鲸舰电玩城有限公司',
        legalPerson: '李四',
        registrationNumber: businessForm.value.registrationNumber,
        status: '存续',
        address: '北京市朝阳区科技园区88号',
        // 法定代表人身份证信息
        idNumber: '110101199001011234',
        gender: '男',
        ethnicity: '汉',
        birthDate: '1990年1月1日',
        homeAddress: '北京市朝阳区科技园区88号',
        issuingAuthority: '北京市公安局朝阳分局',
        validityPeriod: '2010.01.01-2030.01.01'
      }
      
      ElMessage.success('企业信息查询成功！')
    } else {
      ElMessage.error('未找到相关企业信息，请检查注册号是否正确')
    }
  } catch (error) {
    ElMessage.error('查询失败，请重试')
  } finally {
    businessSearchLoading.value = false
  }
}

// 生成二维码（人脸验证）
const generateQRCode = async () => {
  qrCodeLoading.value = true
  faceVerificationStatus.value = '正在生成二维码...'
  
  try {
    // 模拟生成二维码
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    faceVerificationStatus.value = '请使用微信扫描验证'
    
    // 模拟人脸验证流程
    setTimeout(() => {
      if (Math.random() > 0.3) { // 70%成功率
        faceVerificationStatus.value = '验证通过 ✓'
        businessVerified.value = true
        faceVerificationResult.value = true // 显示结果通过按钮
        ElMessage.success('人脸验证通过！请点击"结果通过"按钮继续')
      } else {
        faceVerificationStatus.value = '验证失败，请重试'
        businessVerified.value = false
        faceVerificationResult.value = false
      }
    }, 5000)
  } catch (error) {
    faceVerificationStatus.value = '生成失败，请重试'
  } finally {
    qrCodeLoading.value = false
  }
}



// 提交新管理员信息
const submitNewAdminInfo = async () => {
  if (!adminForm.value.newName || !adminForm.value.newPhone || !adminForm.value.newCaptcha || !adminForm.value.newCode) {
    ElMessage.warning('请填写完整的新管理员信息')
    return
  }
  
  try {
    // 验证新管理员手机号格式
    if (!/^1[3-9]\d{9}$/.test(adminForm.value.newPhone.replace(/\s/g, ''))) {
      ElMessage.error('新管理员手机号格式不正确')
      return
    }
    
    // 验证图形验证码
    if (adminForm.value.newCaptcha.toLowerCase() !== newCaptchaText.value.toLowerCase()) {
      ElMessage.error('新管理员图形验证码错误')
      refreshNewCaptcha()
      return
    }
    
    // 模拟验证码验证
    if (adminForm.value.newCode !== '123456') {
      ElMessage.error('新管理员短信验证码错误')
      return
    }
    
    // 创建变更记录
    const newRecord = {
      id: Date.now().toString(),
      status: 'approved', // 直接设置为已通过，因为已经验证了身份
      originalName: currentAdminInfo.value.name || '许占全',
      originalPhone: currentAdminInfo.value.phone || '13025136328',
      newName: adminForm.value.newName,
      newPhone: adminForm.value.newPhone,
      submitTime: new Date().toLocaleString('zh-CN'),
      reviewTime: new Date().toLocaleString('zh-CN'),
      reviewer: '系统自动验证',
      remark: selectedVerificationMethod.value === 'sms' ? '短信验证' : '企业资质验证'
    }
    
    // 添加到审核记录
    reviewRecords.value.unshift(newRecord)
    
    // 保存新管理员信息作为当前管理员
    currentAdminInfo.value = {
      name: newRecord.newName,
      phone: newRecord.newPhone
    }
    
    // 根据验证方式处理不同的结果展示
    if (selectedVerificationMethod.value === 'sms') {
      // 短信验证方式：显示修改成功界面
      showAdminReview.value = true
      ElMessage.success('管理员变更成功！新管理员信息已生效')
    } else {
      // 企业验证方式：显示变更结果界面
      showAdminReview.value = true
      ElMessage.success('管理员变更成功！新管理员信息已生效')
    }
    
  } catch (error) {
    ElMessage.error('提交失败，请重试')
  }
}

// 显示手机界面预览
const showMobileVerificationGuide = () => {
  showMobileGuide.value = true
  // 直接进入人脸识别界面，跳过实名授权
  mobileStep.value = 'face'
  agreeToPrivacy.value = false
  faceRecognitionSuccess.value = false
  ElMessage.info('正在进入人脸识别界面...')
}

// 开始人脸识别
const startFaceRecognition = () => {
  ElMessage.info('正在进行人脸识别...')
  
  // 模拟识别过程
  setTimeout(() => {
    if (Math.random() > 0.3) { // 70%成功率
      faceRecognitionSuccess.value = true
      ElMessage.success('人脸识别成功！')
    } else {
      ElMessage.error('人脸识别失败，请重试')
    }
  }, 3000)
}

// 完成人脸识别
const completeFaceRecognition = () => {
  ElMessage.success('法定代表人身份验证完成！')
  showMobileGuide.value = false
  
  // 重置状态
  businessVerified.value = true
  mobileStep.value = 'auth'
  faceRecognitionSuccess.value = false
  agreeToPrivacy.value = false
  
  // 更新验证状态文本
  faceVerificationStatus.value = '验证通过 ✓'
}

// 生成随机验证码
const generateCaptcha = () => {
  const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZabcdefghjkmnpqrstuvwxyz23456789'
  let result = ''
  for (let i = 0; i < 4; i++) {
    result += chars.charAt(Math.floor(Math.random() * chars.length))
  }
  return result
}

// 刷新原管理员图形验证码
const refreshOriginalCaptcha = () => {
  originalCaptchaText.value = generateCaptcha()
}

// 刷新新管理员图形验证码
const refreshNewCaptcha = () => {
  newCaptchaText.value = generateCaptcha()
}

// 发送原管理员验证码
const sendOriginalCode = async () => {
  if (!adminForm.value.originalPhone) {
    ElMessage.error('请输入原管理员手机号码')
    return
  }
  
  if (!adminForm.value.originalCaptcha) {
    ElMessage.error('请输入图形验证码')
    return
  }
  
  if (adminForm.value.originalCaptcha.toUpperCase() !== originalCaptchaText.value.toUpperCase()) {
    ElMessage.error('图形验证码错误')
    refreshOriginalCaptcha()
    return
  }
  
  // 模拟发送验证码
  tableLoading.value = true
  try {
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    // 开始倒计时
    originalCodeCountdown.value = 60
    const timer = setInterval(() => {
      originalCodeCountdown.value--
      if (originalCodeCountdown.value <= 0) {
        clearInterval(timer)
      }
    }, 1000)
    
    ElMessage.success('验证码已发送')
    
  } catch (error) {
    ElMessage.error('发送验证码失败')
  } finally {
    tableLoading.value = false
  }
}

// 发送新管理员验证码
const sendNewCode = async () => {
  if (!adminForm.value.newPhone) {
    ElMessage.error('请输入新管理员手机号码')
    return
  }
  
  if (!adminForm.value.newCaptcha) {
    ElMessage.error('请输入图形验证码')
    return
  }
  
  if (adminForm.value.newCaptcha.toUpperCase() !== newCaptchaText.value.toUpperCase()) {
    ElMessage.error('图形验证码错误')
    refreshNewCaptcha()
    return
  }
  
  // 模拟发送验证码
  tableLoading.value = true
  try {
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    // 开始倒计时
    newCodeCountdown.value = 60
    const timer = setInterval(() => {
      newCodeCountdown.value--
      if (newCodeCountdown.value <= 0) {
        clearInterval(timer)
      }
    }, 1000)
    
    ElMessage.success('验证码已发送')
    
  } catch (error) {
    ElMessage.error('发送验证码失败')
  } finally {
    tableLoading.value = false
  }
}

// 提交变更管理员
const submitAdminChange = async () => {
  // 验证表单，如果有校验不通过就提示问题
  if (!adminForm.value.originalName) {
    ElMessage.error('请输入原管理员姓名')
    return
  }
  
  if (!adminForm.value.originalPhone) {
    ElMessage.error('请输入原管理员手机号码')
    return
  }
  
  if (!adminForm.value.originalCode) {
    ElMessage.error('请输入原管理员验证码')
    return
  }
  
  if (!adminForm.value.newName) {
    ElMessage.error('请输入新管理员姓名')
    return
  }
  
  if (!adminForm.value.newPhone) {
    ElMessage.error('请输入新管理员手机号码')
    return
  }
  
  if (!adminForm.value.newCode) {
    ElMessage.error('请输入新管理员验证码')
    return
  }
  
  try {
    await ElMessageBox.confirm(
      '确认提交变更管理员？',
      '确认操作',
      {
        confirmButtonText: '确认',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟提交操作
    tableLoading.value = true
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    // 创建成功记录（不需要审核，直接成功）
    const newRecord = {
      id: 'ADMIN_' + Date.now(),
      status: 'approved',
      originalName: adminForm.value.originalName,
      originalPhone: adminForm.value.originalPhone,
      newName: adminForm.value.newName,
      newPhone: adminForm.value.newPhone,
      submitTime: new Date().toLocaleString('zh-CN'),
      reviewTime: new Date().toLocaleString('zh-CN'),
      reviewer: '系统自动审核',
      remark: '短信验证码验证通过，管理员变更已生效'
    }
    
    // 添加到审核记录列表
    reviewRecords.value.unshift(newRecord)
    
    // 设置变更结果界面数据
    reviewForm.value = { ...newRecord }
    
    // 保存新管理员信息作为当前管理员
    currentAdminInfo.value = {
      name: newRecord.newName,
      phone: newRecord.newPhone
    }
    
    // 显示变更结果界面
    showAdminReview.value = true
    
    ElMessage.success('管理员变更成功！新管理员信息已生效')
    
  } catch (error) {
    if (error !== 'cancel') {
      ElMessage.error('提交失败')
    }
  } finally {
    tableLoading.value = false
  }
}

// 关闭弹窗
const handleDialogClose = () => {
  changeAdminDialogVisible.value = false
  showAdminReview.value = false
  showCertification.value = false
  activeVerificationTab.value = 'sms' // 重置到短信验证tab
  // 重置表单
  Object.keys(adminForm.value).forEach(key => {
    adminForm.value[key] = ''
  })
  uploadForm.value = {
    newName: '',
    newPhone: '',
    captcha: '',
    verifyCode: '',
    businessLicense: null,
    legalPersonFront: null,
    legalPersonBack: null,
    legalPersonWithId: null
  }
  originalCodeCountdown.value = 0
  newCodeCountdown.value = 0
  uploadCodeCountdown.value = 0
  refreshOriginalCaptcha()
  refreshNewCaptcha()
  refreshUploadCaptcha()
}

// 重新提交申请
const reSubmitApplication = () => {
  // 删除待审核的申请
  const index = reviewRecords.value.findIndex(record => record.id === reviewForm.value.id)
  if (index !== -1) {
    reviewRecords.value.splice(index, 1)
  }
  
  // 显示申请表单
  showAdminReview.value = false
  handleDialogClose()
  
  // 重新打开申请表单
  setTimeout(() => {
    changeAdminDialogVisible.value = true
    refreshOriginalCaptcha()
    refreshNewCaptcha()
  }, 300)
}

// 模拟审核成功
const simulateApprovalSuccess = () => {
  try {
    ElMessageBox.confirm(
      '确认模拟审核通过？这将把当前申请状态改为已通过。',
      '确认操作',
      {
        confirmButtonText: '确认通过',
        cancelButtonText: '取消',
        type: 'success'
      }
    ).then(() => {
      // 更新审核记录状态
      const index = reviewRecords.value.findIndex(record => record.id === reviewForm.value.id)
      if (index !== -1) {
        reviewRecords.value[index] = {
          ...reviewRecords.value[index],
          status: 'approved',
          reviewTime: new Date().toLocaleString('zh-CN'),
          reviewer: '系统模拟审核',
          remark: reviewForm.value.remark + ' [已通过系统模拟审核]'
        }
      }
      
      // 更新当前显示的表单
      reviewForm.value = {
        ...reviewForm.value,
        status: 'approved',
        reviewTime: new Date().toLocaleString('zh-CN'),
        reviewer: '系统模拟审核',
        remark: reviewForm.value.remark + ' [已通过系统模拟审核]'
      }
      
      ElMessage.success('模拟审核成功，申请状态已更新为已通过')
    }).catch(() => {
      // 用户取消操作
    })
  } catch (error) {
    ElMessage.error('操作失败')
  }
}

// 审核结果相关方法
const getReviewIcon = (status) => {
  const icons = {
    'pending': 'warning',
    'approved': 'success',
    'rejected': 'error'
  }
  return icons[status] || 'info'
}

const getReviewTitle = (status) => {
  const titles = {
    'pending': '申请已提交，等待审核',
    'approved': '申请已通过',
    'rejected': '申请被拒绝'
  }
  return titles[status] || '未知状态'
}

const getReviewSubtitle = (status) => {
  const subtitles = {
    'pending': '您的变更管理员申请已提交，请耐心等待审核结果',
    'approved': '恭喜！您的变更管理员申请已通过审核',
    'rejected': '很抱歉，您的变更管理员申请未能通过审核'
  }
  return subtitles[status] || '未知状态'
}

const getReviewStatusType = (status) => {
  const types = {
    'pending': 'warning',
    'approved': 'success',
    'rejected': 'danger'
  }
  return types[status] || 'info'
}

const getReviewStatusText = (status) => {
  const texts = {
    'pending': '待审核',
    'approved': '已通过',
    'rejected': '已拒绝'
  }
  return texts[status] || '未知'
}

// 切换到上传资质tab
const handleUploadCertification = () => {
  activeVerificationTab.value = 'upload'
  // 初始化上传验证码
  refreshUploadCaptcha()
}

// handleBackToForm 已废弃，使用 tab 切换替代

// 处理营业执照上传
const handleBusinessLicenseChange = (file) => {
  uploadForm.value.businessLicense = file
  // 模拟OCR读取营业执照信息
  setTimeout(() => {
    extractedDocumentInfo.value.businessLicenseName = '李四' // 模拟营业执照法人姓名
    
    // 自动验证证件信息一致性
    validateDocumentConsistency()
  }, 500)
}

// 处理法人身份证正面上传
const handleLegalPersonFrontChange = (file) => {
  uploadForm.value.legalPersonFront = file
  // 模拟OCR读取身份证信息
  setTimeout(() => {
    extractedDocumentInfo.value.idCardName = '李四' // 模拟身份证姓名
    extractedDocumentInfo.value.idCardNumber = '11010119900101XXXX' // 模拟身份证号
    
    // 自动验证证件信息一致性
    validateDocumentConsistency()
  }, 500)
}

// 处理法人身份证反面上传
const handleLegalPersonBackChange = (file) => {
  uploadForm.value.legalPersonBack = file
}

// 处理法人手持身份证上传
const handleLegalPersonWithIdChange = (file) => {
  uploadForm.value.legalPersonWithId = file
  
  // 模拟人脸识别验证（实际项目应调用人脸识别API）
  setTimeout(() => {
    if (Math.random() > 0.3) { // 70%通过率模拟
      ElMessage.success('手持身份证照片验证通过，人脸识别匹配成功')
    } else {
      ElMessage.warning('手持身份证照片人脸识别匹配度较低，请重新拍照')
    }
  }, 1000)
}

// 验证证件信息一致性
const validateDocumentConsistency = () => {
  const { businessLicenseName, idCardName } = extractedDocumentInfo.value
  const { newName } = uploadForm.value
  
  // 检查证件信息是否完整
  if (businessLicenseName && idCardName) {
    extractedDocumentInfo.value.isInfoConsistent = businessLicenseName === idCardName
    
    if (extractedDocumentInfo.value.isInfoConsistent) {
      ElMessage.success('证件信息一致性验证通过')
    } else {
      ElMessage.warning('营业执照法人姓名与身份证姓名不一致，请重新上传证件')
    }
  }
  
  // 检查新管理员姓名与证件姓名一致性
  if (newName && idCardName && newName !== idCardName) {
    ElMessage.warning(`新管理员姓名与证件姓名不一致，可能存在身份冒用风险`)
  }
}



// 刷新上传图形验证码
const refreshUploadCaptcha = () => {
  uploadCaptchaText.value = generateCaptcha()
}

// 发送上传验证码
const sendUploadCode = async () => {
  if (!uploadForm.value.newPhone) {
    ElMessage.error('请输入新管理员手机号码')
    return
  }
  
  if (!uploadForm.value.captcha) {
    ElMessage.error('请输入图形验证码')
    return
  }
  
  if (uploadForm.value.captcha.toUpperCase() !== uploadCaptchaText.value.toUpperCase()) {
    ElMessage.error('图形验证码错误')
    refreshUploadCaptcha()
    return
  }
  
  // 模拟发送验证码
  tableLoading.value = true
  try {
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    // 开始倒计时
    uploadCodeCountdown.value = 60
    const timer = setInterval(() => {
      uploadCodeCountdown.value--
      if (uploadCodeCountdown.value <= 0) {
        clearInterval(timer)
      }
    }, 1000)
    
    ElMessage.success('验证码已发送')
    
  } catch (error) {
    ElMessage.error('发送验证码失败')
  } finally {
    tableLoading.value = false
  }
}



// 提交资质上传
const submitUpload = async () => {
  // 验证表单
  if (!uploadForm.value.newName) {
    ElMessage.error('请输入新管理员姓名')
    return
  }
  
  if (!uploadForm.value.newPhone) {
    ElMessage.error('请输入新管理员手机号码')
    return
  }
  
  if (!uploadForm.value.captcha) {
    ElMessage.error('请输入图形验证码')
    return
  }
  
  if (uploadForm.value.captcha.toUpperCase() !== uploadCaptchaText.value.toUpperCase()) {
    ElMessage.error('图形验证码错误')
    refreshUploadCaptcha()
    return
  }
  
  if (!uploadForm.value.verifyCode) {
    ElMessage.error('请输入手机验证码')
    return
  }
  
  // 验证图片上传（必填项）
  if (!uploadForm.value.businessLicense) {
    ElMessage.error('必须提交营业执照图片')
    return
  }
  
  if (!uploadForm.value.legalPersonFront) {
    ElMessage.error('必须提交法人身份证正面图片')
    return
  }
  
  if (!uploadForm.value.legalPersonBack) {
    ElMessage.error('必须提交法人身份证反面图片')
    return
  }
  
  if (!uploadForm.value.legalPersonWithId) {
    ElMessage.error('必须提交法人手持身份证图片')
    return
  }
  
  // 增强安全验证：证件信息一致性校验
  const { isInfoConsistent, idCardName } = extractedDocumentInfo.value
  
  // 验证证件信息是否一致
  if (!isInfoConsistent) {
    try {
      await ElMessageBox.confirm(
        '营业执照法人姓名与身份证姓名不一致，可能存在证件冒用风险。建议重新上传一致的证件信息。',
        '证件信息不一致',
        {
          confirmButtonText: '继续变更',
          cancelButtonText: '重新上传',
          type: 'warning',
          confirmButtonClass: 'el-button--danger'
        }
      )
    } catch (error) {
      ElMessage.warning('请确保证件信息一致性后再提交')
      return
    }
  }
  
  // 验证新管理员姓名与证件姓名一致性
  if (idCardName && uploadForm.value.newName !== idCardName) {
    await ElMessageBox.confirm(
      `新管理员姓名（${maskName(uploadForm.value.newName)}）与证件姓名（${maskName(idCardName)}）不一致，存在身份冒用风险。\n\n为确保账户安全，请确保证件信息填写正确后再继续变更。`,
      '姓名不一致风险提示',
      {
        confirmButtonText: '重新填写',
        type: 'warning',
        showCancelButton: false,
        dangerouslyUseHTMLString: true
      }
    )
    return
  }
  
  // 由于之前删除了安全风险等级验证，这里直接进行提交确认
  try {
    await ElMessageBox.confirm(
      '确认提交资质证明并完成管理员变更？',
      '确认操作',
      {
        confirmButtonText: '确认',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟提交操作
    tableLoading.value = true
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    // 创建成功记录
    const newRecord = {
      id: 'ADMIN_CERT_' + Date.now(),
      status: 'approved',
      originalName: '通过资质证明验证',
      originalPhone: '-',
      newName: uploadForm.value.newName,
      newPhone: uploadForm.value.newPhone,
      submitTime: new Date().toLocaleString('zh-CN'),
      reviewTime: new Date().toLocaleString('zh-CN'),
      reviewer: '系统自动审核',
      remark: `资质证明验证通过，管理员变更已生效`
    }
    
    // 添加到记录列表
    reviewRecords.value.unshift(newRecord)
    
    // 设置变更结果界面数据
    reviewForm.value = { ...newRecord }
    
    // 保存新管理员信息作为当前管理员
    currentAdminInfo.value = {
      name: newRecord.newName,
      phone: newRecord.newPhone
    }
    
    // 显示变更结果界面
    showAdminReview.value = true
    
    ElMessage.success('管理员变更成功！新管理员信息已生效')
    
  } catch (error) {
    if (error !== 'cancel') {
      ElMessage.error('提交失败')
    }
  } finally {
    tableLoading.value = false
  }
}

const handleChangeAdmin = async () => {
  try {
    await ElMessageBox.confirm(
      `确认将选中的 ${selectedRows.value.length} 名员工设为管理员？`,
      '变更管理员确认',
      {
        confirmButtonText: '确认变更',
        cancelButtonText: '取消',
        type: 'success'
      }
    )
    
    // 模拟变更管理员操作
    ElMessage.success(`已将 ${selectedRows.value.length} 名员工设为管理员`)
    
    // 清空选择
    selectedRows.value = []
    
  } catch (error) {
    // 用户取消操作
  }
}

// 邀请审核方法
const handleInviteSearch = () => {
  inviteCurrentPage.value = 1
  fetchInviteData()
}

const resetInviteFilter = () => {
  inviteSearchKeyword.value = ''
  statusFilter.value = ''
  dateRange.value = []
  inviteCurrentPage.value = 1
  fetchInviteData()
}

const fetchInviteData = async () => {
  inviteLoading.value = true
  try {
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 500))
    
    let filteredData = [...mockInviteData]
    
    // 搜索过滤
    if (inviteSearchKeyword.value) {
      const keyword = inviteSearchKeyword.value.toLowerCase()
      filteredData = filteredData.filter(item => 
        item.staffName.toLowerCase().includes(keyword) ||
        item.phone.includes(keyword) ||
        item.email.toLowerCase().includes(keyword)
      )
    }
    
    // 状态过滤
    if (statusFilter.value) {
      filteredData = filteredData.filter(item => item.status === statusFilter.value)
    }
    
    inviteTotal.value = filteredData.length
    
    // 分页
    const start = (inviteCurrentPage.value - 1) * invitePageSize.value
    const end = start + invitePageSize.value
    inviteData.value = filteredData.slice(start, end)
    
  } catch (error) {
    ElMessage.error('获取数据失败')
  } finally {
    inviteLoading.value = false
  }
}

const approveInvite = async (row) => {
  try {
    await ElMessageBox.confirm(
      '确认通过此邀请申请？',
      '确认操作',
      {
        confirmButtonText: '确认',
        cancelButtonText: '取消',
        type: 'success'
      }
    )
    
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    // 更新状态
    const index = mockInviteData.findIndex(item => item.id === row.id)
    if (index !== -1) {
      mockInviteData[index].status = 'approved'
      mockInviteData[index].reviewTime = new Date().toLocaleString()
      mockInviteData[index].reviewer = '当前管理员'
      mockInviteData[index].remark = '审核通过'
    }
    
    ElMessage.success('邀请通过成功')
    fetchInviteData()
    
  } catch (error) {
    // 用户取消操作
  }
}

const rejectInvite = async (row) => {
  try {
    await ElMessageBox.confirm(
      '确认拒绝此邀请申请？',
      '确认操作',
      {
        confirmButtonText: '确认',
        cancelButtonText: '取消',
        type: 'warning'
      }
    )
    
    // 模拟API调用
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    // 更新状态
    const index = mockInviteData.findIndex(item => item.id === row.id)
    if (index !== -1) {
      mockInviteData[index].status = 'rejected'
      mockInviteData[index].reviewTime = new Date().toLocaleString()
      mockInviteData[index].reviewer = '当前管理员'
      mockInviteData[index].remark = '拒绝申请'
    }
    
    ElMessage.success('邀请拒绝成功')
    fetchInviteData()
    
  } catch (error) {
    // 用户取消操作
  }
}

const viewInviteDetails = (row) => {
  // 查看详情逻辑
  console.log('查看详情:', row)
}

const getStatusType = (status) => {
  const statusMap = {
    'pending': 'warning',
    'approved': 'success',
    'rejected': 'danger'
  }
  return statusMap[status] || 'info'
}

const getStaffStatusType = (status) => {
  const statusMap = {
    '启用': 'success',
    '过期': 'warning',
    '禁用': 'danger'
  }
  return statusMap[status] || 'info'
}

const getPositionType = (position) => {
  const positionMap = {
    '超级管理员': 'danger',
    '管理员': 'warning',
    '门店店长': 'primary',
    '收银员': 'success'
  }
  return positionMap[position] || 'info'
}

const tableRowClassName = ({ row, rowIndex }) => {
  if (row.position === '超级管理员') {
    return 'super-admin-row'
  }
  return ''
}

const getStatusText = (status) => {
  const statusMap = {
    'pending': '待审核',
    'approved': '已通过',
    'rejected': '已拒绝'
  }
  return statusMap[status] || '未知'
}

const formatDate = (dateString) => {
  if (!dateString) return '-'
  const date = new Date(dateString)
  return date.toLocaleString('zh-CN')
}

// 姓名脱敏处理
const maskName = (name) => {
  if (!name) return ''
  if (name.length === 2) {
    // 二字姓名，隐藏姓，显示名
    return `*${name.charAt(1)}`
  } else if (name.length >= 3) {
    // 三字及以上，隐藏中间字
    const firstChar = name.charAt(0)
    const lastChar = name.charAt(name.length - 1)
    const middleStars = '*'.repeat(name.length - 2)
    return `${firstChar}${middleStars}${lastChar}`
  }
  return name
}

// 手机号脱敏处理
const maskPhone = (phone) => {
  if (!phone) return ''
  if (phone.length !== 11) return phone
  // 隐藏中间四位，保留前三位和后四位
  const prefix = phone.substring(0, 3)
  const suffix = phone.substring(7)
  return `${prefix}****${suffix}`
}

// 生命周期
onMounted(() => {
  // 默认加载员工管理数据
  // 初始化上传验证码
  refreshUploadCaptcha()
})
</script>

<style scoped>
.page-container {
  padding: 20px;
}

.page-header {
  margin-bottom: 20px;
}

.page-title {
  margin: 0;
  color: #30BB83;
  font-size: 24px;
  font-weight: 600;
}

/* Tab导航样式 */
.tab-nav {
  display: flex;
  border-bottom: 2px solid #e5e5e5;
  margin-bottom: 20px;
}

.tab-item {
  padding: 12px 24px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  color: #666;
  border-bottom: 2px solid transparent;
  margin-bottom: -2px;
  transition: all 0.3s;
  position: relative;
}

.tab-item:hover {
  color: #30BB83;
  background: rgba(48, 187, 131, 0.05);
}

.tab-item.active {
  color: #4C9DFF;
  border-bottom-color: #4C9DFF;
  font-weight: 600;
}

.tab-content {
  min-height: 400px;
}

/* 表格样式优化 */
:deep(.el-card__header) {
  padding: 16px 20px;
  border-bottom: 1px solid #e5e5e5;
}

:deep(.el-table) {
  font-size: 14px;
}

:deep(.el-table th) {
  background-color: #f8f9fa;
  color: #333;
  font-weight: 600;
}

:deep(.el-table--striped .el-table__body tr.el-table__row--striped td) {
  background-color: #fafafa;
}

:deep(.el-pagination) {
  justify-content: flex-end;
}

/* 表格样式优化 */
:deep(.el-table) {
  font-size: 14px;
}

:deep(.el-table th) {
  background-color: #f8f9fa;
  color: #333;
  font-weight: 600;
  white-space: nowrap;
}

:deep(.el-table--striped .el-table__body tr.el-table__row--striped td) {
  background-color: #fafafa;
}

:deep(.el-table .super-admin-row) {
  background-color: #fff2f0;
}

:deep(.el-table .super-admin-row:hover > td) {
  background-color: #ffe6e6 !important;
}

:deep(.el-table .cell) {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

:deep(.el-table .el-tag) {
  font-size: 12px;
  padding: 2px 8px;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .tab-nav {
    flex-direction: column;
    border-bottom: none;
    border-left: 2px solid #e5e5e5;
  }
  
  .tab-item {
    border-bottom: none;
    border-left: 2px solid transparent;
    margin-bottom: 0;
    margin-left: -2px;
  }
  
  .tab-item.active {
    border-left-color: #4C9DFF;
    border-bottom-color: transparent;
  }
  
  :deep(.el-card__header > div) {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
  }
  
  :deep(.el-card__header > div > *) {
    width: 100%;
  }
  
  /* 移动端表格优化 */
  :deep(.el-table) {
    font-size: 12px;
  }
  
  :deep(.el-table th),
  :deep(.el-table td) {
    padding: 8px 4px;
  }
  
  :deep(.el-table .el-button) {
    font-size: 11px;
    padding: 4px 8px;
  }
  
  :deep(.el-table .el-tag) {
    font-size: 10px;
    padding: 1px 6px;
  }
}

/* 超小屏幕优化 */
@media (max-width: 480px) {
  .page-container {
    padding: 10px;
  }
  
  :deep(.el-table) {
    font-size: 11px;
  }
  
  :deep(.el-table th),
  :deep(.el-table td) {
    padding: 6px 2px;
  }
  
  :deep(.el-table .el-button) {
    font-size: 10px;
    padding: 3px 6px;
    margin: 1px;
  }
}

/* 防止文字折叠和换行样式 */
:deep(.el-form-item__label) {
  white-space: nowrap;
  line-height: 1.5;
}

:deep(.el-upload__tip) {
  white-space: nowrap;
  line-height: 1.5;
  font-size: 12px;
  margin-top: 8px;
}

/* 上传区域样式优化 */
:deep(.el-upload) {
  width: 100%;
}

:deep(.el-upload .el-button) {
  width: 100px;
  height: 32px;
  font-size: 14px;
  white-space: nowrap;
}

/* 弹窗内容防止文字折叠 */
:deep(.el-dialog__body .el-form-item__label) {
  min-width: 120px;
  flex-shrink: 0;
}

:deep(.el-dialog__body .el-form-item) {
  margin-bottom: 25px;
}

/* 简洁的上传样式和对齐 */
.upload-simple {
  width: 100%;
}

:deep(.upload-simple .el-upload) {
  display: inline-block;
  vertical-align: top;
}

:deep(.upload-simple .el-button) {
  min-width: 100px;
  height: 32px;
  line-height: 1.5;
  text-align: center;
  margin: 0;
  margin-bottom: 8px;
}

:deep(.upload-simple .el-upload__tip) {
  display: block;
  margin-top: 8px;
  font-size: 12px;
  line-height: 1.5;
  white-space: normal;
  word-break: break-all;
  margin-left: 0;
}

/* 弹窗中的表单项对齐优化 */
:deep(.el-dialog__body .el-form-item) {
  align-items: flex-start;
}

:deep(.el-dialog__body .el-form-item__content) {
  flex: 1;
  line-height: 1.5;
}

:deep(.el-dialog__body .el-form-item__label) {
  line-height: 32px;
  padding-top: 0;
  padding-bottom: 0;
  height: 32px;
  display: flex;
  align-items: center;
  min-width: 120px;
  flex-shrink: 0;
  justify-content: flex-end;
  padding-right: 12px;
}

:deep(.el-dialog__body .el-form-item__content) {
  flex: 1;
  line-height: 1.5;
  padding-left: 0;
}

/* 上传区域间距优化 */
:deep(.el-dialog__body .el-form-item) {
  margin-bottom: 22px;
  padding-left: 20px;
  padding-right: 20px;
}

/* 弹窗内容区域整体间距 */
:deep(.el-dialog__body) {
  padding: 20px 30px !important;
}

/* 资质证明分隔线优化 */
:deep(.el-divider) {
  margin: 25px 0 20px 0;
}

/* 验证方式 Tab 样式 */
.verification-tab {
  padding: 12px 24px;
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
  color: #666;
  border-bottom: 2px solid transparent;
  margin-bottom: -2px;
  transition: all 0.3s;
  position: relative;
  margin-right: 5px;
}

.verification-tab:hover {
  color: #4C9DFF;
  background: rgba(76, 157, 255, 0.05);
}

.verification-tab.active {
  color: #4C9DFF;
  border-bottom-color: #4C9DFF;
  font-weight: 600;
}
/* 人脸识别对话框动画样式 */
.face-recognition-dialog .el-dialog__header {
  background: linear-gradient(135deg, #4CAF50 0%, #45a049 100%);
  color: white;
  border-radius: 8px 8px 0 0;
}

.face-recognition-dialog .el-dialog__title {
  color: white;
  font-weight: 600;
}

/* 动画定义 */
@keyframes pulse {
  0% { box-shadow: 0 0 0 0 rgba(76, 175, 80, 0.4); }
  70% { box-shadow: 0 0 0 15px rgba(76, 175, 80, 0); }
  100% { box-shadow: 0 0 0 0 rgba(76, 175, 80, 0); }
}

@keyframes cornerPulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.5; transform: scale(0.8); }
}

@keyframes scan {
  0% { top: 0; }
  100% { top: 100%; }
}

@keyframes dotPulse {
  0%, 80%, 100% { 
    transform: scale(0.8);
    background: #bdc3c7;
  }
  40% {
    transform: scale(1.2);
    background: #4CAF50;
  }
}

@keyframes successFade {
  0% { opacity: 0; transform: scale(0.8); }
  100% { opacity: 1; transform: scale(1); }
}

/* 按钮悬停效果 */
.face-recognition-dialog .el-button:hover {
  transform: translateY(-2px);
  transition: all 0.3s ease;
}

.face-recognition-dialog .el-button:active {
  transform: translateY(0);
}

/* 响应式优化 */
@media (max-width: 480px) {
  .face-recognition-dialog {
    width: 95% !important;
    margin: 20px auto;
  }
  
  .face-recognition-dialog .el-dialog__body {
    padding: 15px !important;
  }
}

</style>