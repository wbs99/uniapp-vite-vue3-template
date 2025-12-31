<template>
  <view class="min-h-screen pb-10 bg-gray-50">
    <view class="flex p-6 shadow-lg bg-gradient-to-r from-blue-500 to-purple-600 text-white">
      <text class="text-3xl font-bold">
        Tailwind CSS 示例
      </text>
      <text class="mt-2 block text-blue-100">
        常见使用场景展示
      </text>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        1. 布局和间距
      </text>

      <view class="mb-6">
        <text class="mb-2 block font-semibold text-gray-700">
          Flex 布局
        </text>
        <view class="flex justify-between rounded p-4 bg-gray-100">
          <view class="flex-1 rounded p-3 text-center text-white bg-blue-500">
            左边
          </view>
          <view class="mx-2 flex-1 rounded p-3 text-center text-white bg-green-500">
            中间
          </view>
          <view class="flex-1 rounded p-3 text-center text-white bg-purple-500">
            右边
          </view>
        </view>
      </view>

      <view class="mb-6">
        <text class="mb-2 block font-semibold text-gray-700">
          Grid 布局 (2列)
        </text>
        <view class="grid grid-cols-2 gap-4">
          <view class="rounded p-4 text-center text-white bg-orange-400">
            项目 1
          </view>
          <view class="rounded p-4 text-center text-white bg-pink-400">
            项目 2
          </view>
          <view class="rounded p-4 text-center text-white bg-indigo-400">
            项目 3
          </view>
          <view class="rounded p-4 text-center text-white bg-teal-400">
            项目 4
          </view>
        </view>
      </view>

      <view>
        <text class="mb-2 block font-semibold text-gray-700">
          Padding 和 Margin
        </text>
        <view class="mx-4 my-4 p-6 rounded-lg border-2 border-dashed border-blue-300 bg-blue-50">
          <text class="text-gray-700">
            这个容器有外边距和内边距
          </text>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        2. 文本样式
      </text>

      <view class="space-y-4">
        <text class="block text-lg">
          默认文本大小
        </text>
        <text class="block text-xl font-bold">
          大号加粗文本
        </text>
        <text class="block text-2xl font-extrabold text-red-600">
          超大号红色文本
        </text>
        <text class="block text-sm text-gray-500">
          小号灰色文本
        </text>
        <text class="block text-center">
          居中对齐文本
        </text>
        <text class="block text-right">
          右对齐文本
        </text>
        <text class="block underline decoration-blue-500">
          带下划线的文本
        </text>
        <text class="block line-through decoration-red-500">
          带删除线的文本
        </text>
        <text class="block underline decoration-dotted text-blue-600">
          蓝色虚线下划线
        </text>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        3. 颜色和背景
      </text>

      <view class="space-y-4">
        <view class="rounded-lg p-4 text-white bg-red-500">
          <text>红色背景 白色文字</text>
        </view>

        <view class="p-4 rounded-lg bg-gradient-to-r from-pink-500 via-purple-500 to-indigo-500 text-white">
          <text>渐变背景（粉色到紫色到靛蓝）</text>
        </view>

        <view class="p-4 rounded-lg bg-blue-500/70 text-white">
          <text>70% 不透明度背景</text>
        </view>

        <view class="rounded-lg p-4 bg-gray-100">
          <text class="text-blue-600">
            蓝色文字
          </text>
          <text class="ml-4 text-green-600">
            绿色文字
          </text>
          <text class="ml-4 text-purple-600">
            紫色文字
          </text>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        4. 边框和圆角
      </text>

      <view class="space-y-4">
        <view class="p-4 rounded-lg border border-gray-300">
          <text>1px 边框</text>
        </view>
        <view class="p-4 rounded-lg border-2 border-blue-500">
          <text>2px 蓝色边框</text>
        </view>
        <view class="p-4 rounded-lg border-4 border-green-500">
          <text>4px 绿色边框</text>
        </view>

        <view class="inline-block rounded-sm p-4 text-white bg-orange-400">
          <text>小圆角</text>
        </view>
        <view class="mx-2 inline-block rounded-lg p-4 text-white bg-purple-400">
          <text>中圆角</text>
        </view>
        <view class="inline-block rounded-full px-6 py-4 text-white bg-pink-400">
          <text>完全圆角</text>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        5. 阴影和立体感
      </text>

      <view class="space-y-4">
        <view class="rounded-lg p-4 shadow-sm bg-white">
          <text>小阴影 (shadow-sm)</text>
        </view>
        <view class="rounded-lg p-4 shadow-md bg-white">
          <text>中阴影 (shadow-md)</text>
        </view>
        <view class="rounded-lg p-4 shadow-lg bg-white">
          <text>大阴影 (shadow-lg)</text>
        </view>
        <view class="rounded-lg p-4 shadow-xl bg-white">
          <text>超大阴影 (shadow-xl)</text>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        6. 按钮样式
      </text>

      <view class="space-y-4">
        <view class="flex flex-wrap items-center gap-4">
          <view class="rounded-lg px-6 py-3 bg-blue-500 text-white hover:bg-blue-600 active:bg-blue-700">
            <text>主要按钮</text>
          </view>

          <view class="rounded-lg px-6 py-3 bg-gray-500 text-white hover:bg-gray-600 active:bg-gray-700">
            <text>次要按钮</text>
          </view>

          <view class="rounded-lg px-6 py-3 bg-red-500 text-white hover:bg-red-600 active:bg-red-700">
            <text>危险按钮</text>
          </view>
        </view>

        <view class="flex items-center gap-4">
          <view class="rounded-lg px-3 py-1 text-sm bg-green-500 text-white">
            小按钮
          </view>
          <view class="rounded-lg px-4 py-2 bg-green-500 text-white">
            中按钮
          </view>
          <view class="rounded-lg px-6 py-3 text-lg bg-green-500 text-white">
            大按钮
          </view>
        </view>

        <view class="rounded-lg border-2 px-6 py-3 border-blue-500 text-blue-500 hover:bg-blue-500 hover:text-white">
          <text>轮廓按钮</text>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        7. 卡片容器
      </text>

      <view class="rounded-xl p-6 shadow-lg bg-white transition-shadow hover:shadow-2xl">
        <view class="mb-4 h-32 rounded-lg bg-gradient-to-r from-indigo-400 to-purple-500">
          <view class="flex h-full items-center justify-center">
            <text class="text-2xl text-white/80">
              📷 图片占位符
            </text>
          </view>
        </view>
        <text class="mb-2 text-xl font-bold text-gray-800">
          卡片标题
        </text>
        <text class="mb-4 block text-gray-600">
          这是一个卡片容器的示例，包含了图片区域、标题和描述内容。使用阴影和圆角来增加立体感。
        </text>
        <view class="flex justify-between">
          <view class="rounded-lg px-4 py-2 bg-blue-500 text-white">
            <text>了解更多</text>
          </view>
          <text class="text-gray-400">
            2024-01-01
          </text>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        8. 响应式设计
      </text>

      <view class="mb-4">
        <text class="mb-2 block text-gray-600">
          小屏幕单列，中等屏幕2列，大屏幕3列
        </text>
      </view>

      <view class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
        <view class="rounded-lg p-6 text-center bg-yellow-400 text-white">
          <text class="block text-lg font-bold">
            项目 1
          </text>
          <text class="text-sm text-yellow-100">
            自适应宽度
          </text>
        </view>
        <view class="rounded-lg p-6 text-center bg-orange-400 text-white">
          <text class="block text-lg font-bold">
            项目 2
          </text>
          <text class="text-sm text-orange-100">
            自适应宽度
          </text>
        </view>
        <view class="rounded-lg p-6 text-center bg-red-400 text-white">
          <text class="block text-lg font-bold">
            项目 3
          </text>
          <text class="text-sm text-red-100">
            自适应宽度
          </text>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        9. Flex 实用工具
      </text>

      <view class="space-y-6">
        <view class="rounded-lg p-4 bg-gray-100">
          <text class="mb-2 block text-sm text-gray-600">
            flex-grow (元素占据剩余空间)
          </text>
          <view class="flex items-center gap-2">
            <view class="h-10 w-16 rounded bg-blue-500" />
            <view class="h-10 flex-grow rounded bg-green-500" />
            <view class="h-10 w-16 rounded bg-purple-500" />
          </view>
        </view>

        <view class="rounded-lg p-4 bg-gray-100">
          <text class="mb-2 block text-sm text-gray-600">
            垂直对齐方式
          </text>
          <view class="flex items-start gap-2">
            <view class="h-16 w-16 rounded bg-pink-500" />
            <view class="h-8 w-16 rounded bg-indigo-500" />
            <view class="h-24 w-16 rounded bg-teal-500" />
          </view>
        </view>

        <view class="flex items-center justify-center rounded-lg p-4 bg-gray-100">
          <view class="rounded-lg px-6 py-3 bg-orange-500 text-white">
            <text>居中内容</text>
          </view>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md bg-white">
      <text class="mb-4 block text-xl font-bold text-gray-800">
        10. 状态伪类
      </text>

      <view class="space-y-4">
        <view class="rounded-lg p-4 transition-all bg-blue-500 text-white hover:bg-blue-600 hover:scale-105 hover:shadow-lg">
          <text>悬停时变色、放大、增加阴影</text>
        </view>

        <view class="rounded-lg p-4 bg-green-500 text-white active:bg-green-700 active:scale-95">
          <text>点击时变深色、缩小</text>
        </view>

        <view class="rounded-lg border-2 p-4 border-purple-300 text-purple-600 focus:border-purple-500 focus:bg-purple-50">
          <text>聚焦时边框变深、背景变色</text>
        </view>

        <view class="rounded-lg p-4 transition-all bg-gradient-to-r from-pink-500 to-orange-500 text-white hover:from-pink-600 hover:to-orange-600 hover:-translate-y-1 hover:shadow-xl">
          <text>组合悬停效果：渐变加深、上移、增强阴影</text>
        </view>
      </view>
    </view>

    <view class="mx-4 mt-6 rounded-lg p-6 shadow-md text-center bg-white text-gray-500">
      <text class="block text-sm">
        Tailwind CSS 示例页面
      </text>
      <text class="mt-1 block text-xs">
        包含常见的布局、样式和交互效果
      </text>
    </view>
  </view>
</template>

<script setup lang="ts">
onLoad(() => {
  console.log('首页加载完成')
})
</script>

<style lang="scss" scoped></style>
