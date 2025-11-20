<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>手机维修检测清单</title>
    <style>
        #preRepairSection, #postRepairSection {
            display: block;
        }
        body {
            font-family: 'Segoe UI', system-ui, sans-serif;
            line-height: 1.5;
            margin: 0 auto;
            padding: 15px;
            max-width: 100%;
            color: #000;
            background-color: #fff;
        }
        h1 {
            text-align: center;
            color: #000;
            font-size: 1.8rem;
            margin-bottom: 20px;
        }
        h2 {
            color: #000;
            border-bottom: 1px solid #ccc;
            padding-bottom: 5px;
            font-size: 1.4rem;
            margin-top: 25px;
        }
        h3 {
            color: #000;
            font-size: 1.2rem;
            margin-top: 15px;
        }
        .progress-container {
            background-color: #f0f0f0;
            border-radius: 10px;
            margin: 15px 0;
            height: 25px;
        }
        .progress-bar {
            background: linear-gradient(90deg, #4CAF50 0%, #81C784 100%);
            border-radius: 10px;
            height: 100%;
            width: 0%;
            text-align: center;
            line-height: 25px;
            color: white;
            font-size: 0.8rem;
        }
        .checklist {
            list-style-type: none;
            padding: 0;
        }
        .checklist li {
            margin: 10px 0;
            padding: 10px;
            background-color: #f9f9f9;
            border-radius: 5px;
            border-left: 3px solid #4CAF50;
            font-size: 0.9rem;
        }
        .checklist input[type="checkbox"] {
            margin-right: 10px;
            width: 15px;
            height: 15px;
        }
        .section {
            margin-bottom: 30px;
            padding: 15px;
            background-color: #fff;
            border-radius: 10px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }
        .toggle-btn {
            padding: 8px 15px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 0.9rem;
        }
        .toggle-btn:hover {
            background-color: #388E3C;
        }
        #resetBtn {
            display: block;
            margin: 15px auto;
            padding: 8px 15px;
            background-color: #f44336;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 0.9rem;
        }
        @media (max-width: 768px) {
            body {
                padding: 10px;
            }
            .checklist li {
                padding: 8px;
            }
        }
    </style>
</head>
<body>
    <h1>手机维修检测清单</h1>
    <div style="display: flex; justify-content: center; gap: 10px; margin-bottom: 15px;">
        <button id="preRepairBtn" class="toggle-btn">维修前</button>
        <button id="postRepairBtn" class="toggle-btn">维修后</button>
    </div>
    <button id="resetBtn">重置所有检测</button>
    <div class="progress-container">
        <div class="progress-bar" id="progress">已完成 0/42 </div>
    </div>
    <div class="section" id="preRepairSection">
        <h2>维修前检测清单</h2>
        <h3>外观与硬件检查</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>外观检查</strong>：全面检查屏幕、机身、边框是否有裂痕、划痕、凹陷或磕伤</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>屏幕显示测试</strong>：分别打开纯白色和纯黑色背景，检查屏幕是否有坏点、亮线、色差或显示异常</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>触摸功能测试</strong>：在屏幕各区域进行点击、滑动、多指触控测试，确认触摸响应准确性</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>物理按键测试</strong>：逐一测试音量键（+/-）、电源键、静音键的按压反馈和功能响应</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>接口完整性检查</strong>：检查Lightning充电接口、扬声器孔、麦克风孔是否有异物、腐蚀或物理损坏</li>
        </ul>
        <h3>摄像系统检测</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>前置摄像头测试</strong>：拍摄测试照片，检查成像清晰度、色彩还原度和对焦功能</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>后置摄像头测试</strong>：拍摄测试照片和视频，测试所有可用焦距倍数（1x、2x、3x等）</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>闪光灯功能测试</strong>：测试LED闪光灯在拍照和手电筒模式下的工作状态</li>
        </ul>
        <h3>传感器系统检测</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>加速度计测试</strong>：打开计算器应用，将手机旋转至横屏模式，确认屏幕自动旋转功能</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>陀螺仪测试</strong>：打开指南针应用，旋转设备确认方向指示准确性</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>距离传感器测试</strong>：拨打电话并将手机贴近面部，确认屏幕自动熄灭功能</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>环境光传感器测试</strong>：开启自动亮度调节，在不同光线环境下确认屏幕亮度自动调节</li>
        </ul>
        <h3>音频系统检测</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>扬声器测试</strong>：播放音频文件，检查外放扬声器音质、音量和是否有杂音</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>麦克风测试</strong>：录制语音备忘录和视频，播放确认前置、后置麦克风收音清晰度</li>
        </ul>
        <h3>网络与连接检测</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>WiFi连接测试</strong>：连接WiFi网络，确认信号强度和网络访问正常</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>蓝牙功能测试</strong>：开启蓝牙搜索并连接外设，确认配对和数据传输功能</li>
        </ul>
        <h3>系统与电池检测</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>电池健康检测</strong>：进入设置-电池-电池健康，记录最大容量百分比和性能状态</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>系统版本确认</strong>：记录当前iOS版本号</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>存储空间检查</strong>：查看可用存储空间，确认存储空间充足（建议保持10%以上可用空间）</li>
        </ul>
        <h3>专业诊断检测</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>AST2诊断程序</strong>：运行Apple Service Toolkit MRI测试，生成完整硬件诊断报告</li>
        </ul>
        <h3>维修前准备确认</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>用户告知确认</strong>：已向用户详细说明检测发现的所有问题，告知维修风险（如系统更新可能导致数据丢失）</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>工程师准备确认</strong>：已准备必要维修工具，佩戴丁腈手套和ESD防静电手环</li>
        </ul>
    </div>
    <div class="section" id="postRepairSection">
        <h2>维修后检测清单</h2>
        <h3>外观与硬件验证</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>外观完整性确认</strong>：确认维修过程中未产生新的划痕、磕伤或损坏</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>屏幕功能验证</strong>：重复维修前屏幕显示和触摸测试，确认功能完全正常</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>按键响应验证</strong>：确认所有物理按键功能和手感正常</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>接口功能验证</strong>：测试所有接口的连接性和功能完整性</li>
        </ul>
        <h3>摄像系统验证</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>摄像头功能验证</strong>：重新测试前后摄像头拍照、录像功能，包括所有焦距倍数切换</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>闪光灯功能验证</strong>：确认闪光灯在各种模式下工作正常</li>
        </ul>
        <h3>传感器系统验证</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>加速度计功能验证</strong>：重新进行计算器横屏测试，确认传感器数据准确</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>陀螺仪功能验证</strong>：重新测试指南针应用，确认旋转检测精度正常</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>距离传感器验证</strong>：重新测试通话时面部遮挡功能</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>环境光传感器验证</strong>：确认自动亮度调节响应正常</li>
        </ul>
        <h3>音频系统验证</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>扬声器功能验证</strong>：确认扬声器音质、音量输出正常，无杂音或失真</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>麦克风功能验证</strong>：确认所有麦克风录音功能清晰正常</li>
        </ul>
        <h3>网络连接验证</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>WiFi和蓝牙验证</strong>：确认网络连接功能完全恢复正常</li>
        </ul>
        <h3>系统与电池验证</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>电池性能验证</strong>：确认电池健康状态，充电功能正常</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>系统稳定性验证</strong>：确认系统版本信息，运行流畅无异常</li>
        </ul>
        <h3>专业诊断验证</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>AST2最终诊断</strong>：运行MRI最终测试，确保所有硬件组件通过诊断</li>
        </ul>
        <h3>维修后专项处理</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>防水密封恢复</strong>：使用气压测试设备进行5分钟保压测试，确保设备气密性恢复</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>设备清洁处理</strong>：清洁前后屏幕、听筒麦克风网罩、按键和机身，去除指纹和维修痕迹</li>
            <li><input type="checkbox" onchange="updateProgress()"> <strong>工程师收尾确认</strong>：收纳所有维修工具，取下丁腈手套和ESD防静电手环</li>
        </ul>
        <h3>客户交付确认</h3>
        <ul class="checklist">
            <li><input type="checkbox" onchange="updateProgress()"> <strong>用户满意度确认</strong>：向用户演示所有修复功能，确认用户对维修结果完全满意</li>
        </ul>
    </div>
    <script>
        function updateProgress() {
            const preCheckboxes = document.querySelectorAll('#preRepairSection input[type="checkbox"]');
            const postCheckboxes = document.querySelectorAll('#postRepairSection input[type="checkbox"]');
            const preCheckedCount = Array.from(preCheckboxes).filter(cb => cb.checked).length;
            const postCheckedCount = Array.from(postCheckboxes).filter(cb => cb.checked).length;
            const totalPre = preCheckboxes.length;
            const totalPost = postCheckboxes.length;
            const totalCount = totalPre + totalPost;
            const checkedCount = preCheckedCount + postCheckedCount;
            const progressBar = document.getElementById('progress');
            const percentage = (checkedCount / totalCount) * 100;
            progressBar.style.width = `${percentage}%`;
            progressBar.textContent = `已完成 ${checkedCount}/42 项检测`;
        }
        document.getElementById('resetBtn').addEventListener('click', () => {
            const checkboxes = document.querySelectorAll('input[type="checkbox"]');
            checkboxes.forEach(cb => cb.checked = false);
            updateProgress();
        });
        document.getElementById('preRepairBtn').addEventListener('click', () => {
            document.getElementById('preRepairSection').style.display = 'block';
            document.getElementById('postRepairSection').style.display = 'none';
        });
        document.getElementById('postRepairBtn').addEventListener('click', () => {
            document.getElementById('postRepairSection').style.display = 'block';
            document.getElementById('preRepairSection').style.display = 'none';
        });
        // 初始化隐藏一个section
        document.getElementById('postRepairSection').style.display = 'none';
        // 添加按钮样式
        const style = document.createElement('style');
        style.textContent = `
            .toggle-btn {
                padding: 10px 20px;
                background-color: #4ecca3;
                color: white;
                border: none;
                border-radius: 5px;
                cursor: pointer;
                transition: background-color 0.3s;
            }
            .toggle-btn:hover {
                background-color: #3f87a6;
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
